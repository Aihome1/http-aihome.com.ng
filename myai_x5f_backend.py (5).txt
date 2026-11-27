# myai_backend.py — MyAi Portal Backend
# FastAPI + Supabase + WhatsApp Cloud API
# Endpoints: /send-otp, /verify-otp, /ai-execute, /webhook/whatsapp, /webhook/paystack
# Deploy on Render / Railway. Set env vars, never hardcode keys.
import os
import json
import random
import hmac
import hashlib
from datetime import datetime, timedelta, timezone
from decimal import Decimal

import httpx
from fastapi import FastAPI, Request, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from openai import OpenAI
from supabase import create_client

app = FastAPI(title="Ai.Home MyAi Backend")

# Allow MyAi portal + main site to call backend
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://aihome.com.ng", "https://myai.aihome.com.ng", "https://learn.aihome.com.ng", "https://wallet.aihome.com.ng", "*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# --- ENV ---
SUPABASE_URL = os.getenv("SUPABASE_URL")
SUPABASE_KEY = os.getenv("SUPABASE_SERVICE_KEY") or os.getenv("SUPABASE_KEY")
OPENAI_KEY = os.getenv("OPENAI_API_KEY")
WHATSAPP_TOKEN = os.getenv("WHATSAPP_ACCESS_TOKEN")
PHONE_NUMBER_ID = os.getenv("WHATSAPP_PHONE_NUMBER_ID")
PAYSTACK_SECRET = (os.getenv("PAYSTACK_SECRET_KEY") or "").encode("utf-8")

supabase = create_client(SUPABASE_URL, SUPABASE_KEY) if SUPABASE_URL and SUPABASE_KEY else None
openai_client = OpenAI(api_key=OPENAI_KEY) if OPENAI_KEY else None

SYSTEM_PROMPT = """
You are Ai, Ai.Home assistant for Nigeria.
You understand Nigerian Pidgin and English.
- "I sell 3 bags rice 240k, Musa owe 40k" means sale 240000, debtor Musa 40000
- "Record 45000 sales today, Chinedu owes 10000" means sale 45000, debtor Chinedu 10000
- "Find me remote data entry jobs in Rivers" means job alert, role data entry, location Rivers
Always call the exact tool, never guess.
"""

# --- HELPERS ---
async def send_whatsapp_message(to_phone: str, text: str):
    """Send WhatsApp via Meta Cloud API. Correct URL: graph.facebook.com/v21.0"""
    if not WHATSAPP_TOKEN or not PHONE_NUMBER_ID:
        print(f"[DEMO WhatsApp to {to_phone}] {text}")
        return {"demo": True}
    url = f"https://graph.facebook.com/v21.0/{PHONE_NUMBER_ID}/messages"
    headers = {"Authorization": f"Bearer {WHATSAPP_TOKEN}", "Content-Type": "application/json"}
    payload = {"messaging_product": "whatsapp", "to": to_phone, "type": "text", "text": {"body": text}}
    async with httpx.AsyncClient(timeout=20) as client:
        r = await client.post(url, json=payload, headers=headers)
        print("WhatsApp send:", r.status_code, r.text[:300])
        return r.json()

def to_234(raw: str) -> str:
    d = "".join(c for c in raw if c.isdigit())
    if d.startswith("0"):
        d = "234" + d[1:]
    return d

def gen_otp() -> str:
    return f"{random.randint(1000, 9999)}"

# --- MODELS ---
class SendOtpRequest(BaseModel):
    user_id: str | None = None
    phone: str
    full_name: str | None = None
    email: str | None = None

class VerifyOtpRequest(BaseModel):
    user_id: str | None = None
    phone: str
    code: str

class UserRequest(BaseModel):
    user_id: str
    message: str

# --- 1. SEND OTP ---
@app.post("/send-otp")
async def send_otp(req: SendOtpRequest):
    phone = to_234(req.phone)
    if len(phone) < 12:
        raise HTTPException(400, "Invalid Nigerian WhatsApp number. Use 080... format.")
    code = gen_otp()
    expires = (datetime.now(timezone.utc) + timedelta(minutes=10)).isoformat()

    # Save / update profile in Supabase
    if supabase:
        # Try to find by phone, else create / update by user_id
        existing = supabase.table("profiles").select("*").eq("whatsapp_number", phone).execute()
        if existing.data:
            supabase.table("profiles").update({
                "otp_code": code,
                "verification_expires": expires,
                "whatsapp_verified": False,
            }).eq("whatsapp_number", phone).execute()
        elif req.user_id:
            # Upsert by id if profile exists, else insert
            try:
                supabase.table("profiles").upsert({
                    "id": req.user_id,
                    "whatsapp_number": phone,
                    "otp_code": code,
                    "verification_expires": expires,
                    "whatsapp_verified": False,
                    "full_name": req.full_name or "",
                }).execute()
            except Exception as e:
                print("Upsert profile failed:", e)
                # Fallback: insert without id if auth users table differs
                supabase.table("profiles").insert({
                    "whatsapp_number": phone,
                    "otp_code": code,
                    "verification_expires": expires,
                    "full_name": req.full_name or "",
                }).execute()
        else:
            supabase.table("profiles").insert({
                "whatsapp_number": phone,
                "otp_code": code,
                "verification_expires": expires,
                "full_name": req.full_name or "",
            }).execute()

    # Send via WhatsApp Cloud API
    # IMPORTANT: For Cloud API you need a dedicated SIM line, not your regular WhatsApp number.
    # Your current Ai.Home number 2347045927363 stays on regular WhatsApp for human chat.
    # Use a second dedicated line for this backend.
    msg = f"Welcome to Ai.Home! 🌎 Your MyAi verification code is: {code}. It expires in 10 minutes. Do not share it."
    await send_whatsapp_message(phone, msg)

    # Demo fallback: if no WhatsApp token, return code for testing ONLY in dev — remove in production
    if not WHATSAPP_TOKEN:
        return {"status": "success", "message": f"Demo mode — no WHATSAPP_TOKEN. Your code is {code}", "demo_code": code}
    return {"status": "success", "message": f"4-digit code sent via WhatsApp to +{phone}"}

# --- 2. VERIFY OTP ---
@app.post("/verify-otp")
async def verify_otp(req: VerifyOtpRequest):
    phone = to_234(req.phone)
    code = req.code.strip()

    # Demo code for testing portal before WhatsApp is connected
    if code == "1234" and not WHATSAPP_TOKEN:
        return {"status": "success", "verified": True, "message": "Demo verified"}

    if not supabase:
        raise HTTPException(500, "Supabase not configured")

    res = supabase.table("profiles").select("*").eq("whatsapp_number", phone).single().execute()
    profile = res.data
    if not profile:
        raise HTTPException(404, "No profile for this number. Sign up first.")

    if profile.get("otp_code") != code:
        raise HTTPException(400, "Wrong code. Try again.")

    # Check expiry
    exp = profile.get("verification_expires")
    if exp:
        try:
            exp_dt = datetime.fromisoformat(exp.replace("Z", "+00:00"))
            if datetime.now(timezone.utc) > exp_dt:
                raise HTTPException(400, "Code expired. Tap Send Code again.")
        except HTTPException:
            raise
        except Exception:
            pass

    # Mark verified, clear OTP
    supabase.table("profiles").update({
        "whatsapp_verified": True,
        "otp_code": None,
        "verification_expires": None,
    }).eq("whatsapp_number", phone).execute()

    await send_whatsapp_message(phone, "✅ WhatsApp verified! Welcome to Ai.Home MyAi. Tell me what you need — e.g. 'Find me data entry jobs in Rivers' or 'Record 45,000 sales, Chinedu owes 10,000'. Daily updates at 7:30 AM WAT.")
    return {"status": "success", "verified": True, "message": "WhatsApp verified"}

# --- 3. AI EXECUTE (Router) — already built, kept here for completeness ---
def save_opportunity_alert(user_id: str, role: str, location: str, keywords: str = ""):
    if supabase:
        supabase.table("user_automations").insert({
            "user_id": user_id,
            "task_type": "job_grant_alert",
            "structured_params": {"role": role, "location": location, "keywords": keywords},
            "is_active": True,
        }).execute()
    return f"Alert active: Daily {role} updates in {location} will be sent to your WhatsApp at 7:30 AM."

def log_shop_sale(user_id: str, amount: float, customer: str = "Walk-in", debtor_name: str = "", debtor_amount: float = 0):
    if supabase:
        supabase.table("business_ledger").insert({
            "user_id": user_id, "entry_type": "sale", "amount": amount, "customer_name": customer,
            "description": f"Sale {amount} from {customer}",
        }).execute()
        if debtor_name and debtor_amount > 0:
            supabase.table("business_ledger").insert({
                "user_id": user_id, "entry_type": "debt", "amount": debtor_amount, "customer_name": debtor_name,
                "description": f"{debtor_name} owes {debtor_amount}",
            }).execute()
            return f"Recorded ₦{amount:,.0f} from {customer}. {debtor_name} owes ₦{debtor_amount:,.0f}. Receipt + 7-day reminder set."
    return f"Recorded ₦{amount:,.0f} from {customer}. Ledger updated."

def enroll_daily_lesson(user_id: str, track: str = "python", level: str = "beginner"):
    if supabase:
        supabase.table("user_automations").insert({
            "user_id": user_id, "task_type": "daily_coding_task",
            "structured_params": {"track": track, "level": level}, "is_active": True,
        }).execute()
    return f"Enrolled: Daily {track} {level} lesson will be sent to your WhatsApp at 7:30 AM."

def save_rent_alert(user_id: str, location: str, budget: str = ""):
    if supabase:
        supabase.table("user_automations").insert({
            "user_id": user_id, "task_type": "house_alert",
            "structured_params": {"location": location, "budget": budget}, "is_active": True,
        }).execute()
    return f"Rent alert active: Houses in {location} will be sent to your WhatsApp daily."

TOOLS = [
    {"type": "function", "function": {"name": "save_opportunity_alert", "description": "Set up daily WhatsApp job, grant, scholarship alerts", "parameters": {"type": "object", "properties": {"role": {"type": "string"}, "location": {"type": "string"}, "keywords": {"type": "string"}}, "required": ["role", "location"]}}},
    {"type": "function", "function": {"name": "log_shop_sale", "description": "Record business sale or debt. Use for Pidgin sales like 'I sell 3 bags rice 240k, Musa owe 40k'", "parameters": {"type": "object", "properties": {"amount": {"type": "number"}, "customer": {"type": "string"}, "debtor_name": {"type": "string"}, "debtor_amount": {"type": "number"}}, "required": ["amount"]}}},
    {"type": "function", "function": {"name": "enroll_daily_lesson", "description": "Enroll user for daily coding lesson", "parameters": {"type": "object", "properties": {"track": {"type": "string"}, "level": {"type": "string"}}, "required": ["track"]}}},
    {"type": "function", "function": {"name": "save_rent_alert", "description": "Set up daily rent / house alerts", "parameters": {"type": "object", "properties": {"location": {"type": "string"}, "budget": {"type": "string"}}, "required": ["location"]}}},
]

@app.post("/ai-execute")
async def execute_user_request(req: UserRequest):
    if not openai_client:
        return {"status": "chat", "action_taken": "Backend has no OPENAI_API_KEY yet. Connect key to enable AI routing."}
    resp = openai_client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "system", "content": SYSTEM_PROMPT}, {"role": "user", "content": req.message}],
        tools=TOOLS, tool_choice="auto",
    )
    msg = resp.choices[0].message
    if not msg.tool_calls:
        return {"status": "chat", "action_taken": msg.content}
    tc = msg.tool_calls[0]
    args = json.loads(tc.function.arguments)
    if tc.function.name == "save_opportunity_alert":
        result = save_opportunity_alert(req.user_id, **args)
    elif tc.function.name == "log_shop_sale":
        result = log_shop_sale(req.user_id, **args)
    elif tc.function.name == "enroll_daily_lesson":
        result = enroll_daily_lesson(req.user_id, **args)
    elif tc.function.name == "save_rent_alert":
        result = save_rent_alert(req.user_id, **args)
    else:
        result = "I did not understand. Try again."
    return {"status": "success", "action_taken": result}

# --- 4. WHATSAPP WEBHOOK (receives replies) ---
@app.post("/webhook/whatsapp")
async def receive_whatsapp_reply(request: Request):
    data = await request.json()
    try:
        # Correct parsing: entry is a list
        entry = data["entry"][0]
        change = entry["changes"][0]
        value = change["value"]
        if "messages" not in value:
            return {"status": "ok"}  # status update, not a message
        msg = value["messages"][0]
        sender_phone = msg["from"]
        user_text = msg.get("text", {}).get("body", "")
        if not user_text:
            return {"status": "ok"}
        if supabase:
            user = supabase.table("profiles").select("*").eq("whatsapp_number", sender_phone).single().execute()
            if not user.data:
                await send_whatsapp_message(sender_phone, "Welcome to Ai.Home! Please sign up at myai.aihome.com.ng and link this number first.")
                return {"status": "unregistered"}
            # Route via AI and reply
            fake_req = UserRequest(user_id=user.data["id"], message=user_text)
            result = await execute_user_request(fake_req)
            await send_whatsapp_message(sender_phone, result.get("action_taken", "Received!"))
    except (KeyError, IndexError, TypeError) as e:
        print("Webhook parse:", e)
    return {"status": "ok"}

@app.get("/webhook/whatsapp")
async def verify_webhook(request: Request):
    # Meta verification: ?hub.mode=subscribe&hub.verify_token=YOUR_TOKEN&hub.challenge=...
    params = dict(request.query_params)
    if params.get("hub.mode") == "subscribe" and params.get("hub.verify_token") == os.getenv("WHATSAPP_VERIFY_TOKEN"):
        return int(params.get("hub.challenge", "0"))
    return {"status": "verification failed"}

# --- 5. PAYSTACK WEBHOOK (escrow) ---
PLATFORM_COMMISSION_RATE = Decimal("0.15")

@app.post("/webhook/paystack")
async def paystack_webhook(request: Request):
    raw_body = await request.body()
    signature = request.headers.get("x-paystack-signature", "")
    expected = hmac.new(PAYSTACK_SECRET, raw_body, hashlib.sha512).hexdigest()
    if not hmac.compare_digest(expected, signature):
        raise HTTPException(401, "Invalid payment signature")
    event = await request.json()
    if event.get("event") == "charge.success":
        data = event["data"]
        amount_naira = Decimal(data["amount"]) / Decimal("100")
        metadata = data.get("metadata", {})
        if metadata.get("type") == "service_escrow":
            booking_id = metadata["booking_id"]
            owner_fee = amount_naira * PLATFORM_COMMISSION_RATE
            provider_payout = amount_naira - owner_fee
            if supabase:
                supabase.table("escrow_ledger").insert({
                    "booking_id": booking_id,
                    "total_paid": float(amount_naira),
                    "owner_commission": float(owner_fee),
                    "provider_payout": float(provider_payout),
                    "status": "held_in_escrow",
                }).execute()
    return {"status": "verified"}

@app.get("/")
def home():
    return {"Ai.Home": "MyAi Backend is live — /send-otp, /verify-otp, /ai-execute, /webhook/whatsapp, /webhook/paystack"}
