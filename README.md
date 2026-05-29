📌 WORKFLOW – 7
AI Lead Scoring + CRM Sync & Follow-up Automation System (n8n)

✅ STEP 1: CLIENT REQUIREMENT
Client: Mid-sized real estate business using Zoho CRM
Problem:
	• Leads coming from website + ads 
	• No proper scoring 
	• Manual CRM updates 
	• No structured follow-up → leads go cold 
Client Wants:
	• Auto lead scoring (HOT / WARM / COLD) 
	• Auto create/update in CRM 
	• Auto email + WhatsApp follow-up 
	• Auto follow-up after delay 

✅ STEP 2: REQUIREMENT UNDERSTANDING
Breakdown:
Requirement	Solution
New lead capture	Webhook
Check existing lead	Zoho API
Score lead	AI node
Store in CRM	Zoho Create/Update
Notify lead	Email + WhatsApp
Follow-up	Wait + IF

✅ STEP 3: REQUIREMENT GATHERING (CLIENT QUESTIONS)
Ask client:
	1. What defines HOT / WARM / COLD lead? 
	2. What email content should be sent? 
	3. WhatsApp message format? 
	4. Follow-up delay (24 hrs / 12 hrs)? 
	5. CRM fields required (budget, timeframe etc.) 
	6. WhatsApp provider? (Twilio / Meta) 

✅ STEP 4: FIRST ACTION STEP
Before building:
✔ Create Zoho CRM custom fields:
	• Budget 
	• Timeframe 
✔ Get:
	• Zoho OAuth credentials 
	• Gmail access 
	• Twilio account 

✅ STEP 5: PAPER WORKFLOW DESIGN
Flow:

Webhook
  ↓
Edit Fields
  ↓
HTTP (Search Lead in Zoho)
  ↓
IF (Lead exists?)
 ├── YES → Update Lead
 └── NO  → AI Scoring
               ↓
            IF (HOT/WARM/COLD)
               ↓
        Create Lead in Zoho
               ↓
        Send Email
               ↓
        Send WhatsApp
               ↓
            Wait
               ↓
        IF (Not Contacted)
               ↓
        Send Follow-up

✅ STEP 6: N8N BUILD (CORE)
1. Webhook Node
	• Method: POST 
	• Data: 

{
  "name": "Karthik",
  "email": "karthik@test.com",
  "budget": 800000,
  "timeframe": "1 month"
}

2. Edit Fields
Map:
	• name 
	• email 
	• budget 
	• timeframe 

3. HTTP Request (Zoho Search)
	• Method: GET 
	• URL: 

https://www.zohoapis.in/crm/v2/Leads/search
	• Query: 

email={{$json.email}}
	• Auth: Zoho OAuth 

4. IF Node (Lead Exists)
Condition:

{{$json.data.length > 0}}

5. Update Lead (TRUE branch)
	• Lead ID: 

{{$json.data[0].id}}
	• Update: 
	• Budget 
	• Timeframe 

6. AI Node (FALSE branch)
Prompt:

You are a lead scoring assistant.

Classify lead into:
HOT / WARM / COLD

Rules:
- Budget > 5L → HOT
- Budget 2L–5L → WARM
- Budget < 2L → COLD

Return only one word.

7. IF Node (HOT?)
Condition:

Output contains "HOT"

8. IF1 Node (WARM?)
Condition:

Output contains "WARM"

9. Zoho Create Lead Nodes
For each branch:
Fields:
	• Name → {{$json.name}} 
	• Email → {{$json.email}} 
	• Budget → {{$json.budget}} 
	• Timeframe → {{$json.timeframe}} 

10. Gmail Node
Subject:

Regarding your inquiry
Body:

Hi {{$json.name}},

Thank you for your interest. Our team will contact you soon.

11. Twilio Node (WhatsApp)
	• Enable: WhatsApp toggle 
Message:

🔥 Hot Lead Alert!

Hi {{$json.name}},

We received your request. Our team will contact you shortly.

12. Wait Node
Mode:
	• Wait for time 
Test:
	• 1 minute
Production: 
	• 24 hours 

13. IF3 Node (Follow-up Condition)
Condition:

{{$json["Lead_Status"] != "Contacted"}}
⚠️ (Basic logic only — not real tracking yet)

14. Follow-up WhatsApp
Message:

Hi {{$json.name}},

Just checking if you're still interested. Let us know!

✅ STEP 7: TESTING
Test Input:

{
  "name": "Karthik",
  "email": "karthik@test.com",
  "budget": 800000,
  "timeframe": "1 month"
}
Expected:
✔ Lead created
✔ Tagged HOT
✔ Email sent
✔ WhatsApp sent
✔ Wait triggered
✔ Follow-up sent

✅ STEP 8: ERROR HANDLING
Common Issues:
	1. Zoho "resource not found"
→ Wrong Lead ID 
	2. OAuth error
→ Reconnect Zoho 
	3. AI not returning clean output
→ Add strict prompt 
	4. WhatsApp not sending
→ Not joined sandbox 

✅ STEP 9: POST-EXECUTION CHECK
✔ Check Zoho lead created
✔ Check email inbox
✔ Check WhatsApp received
✔ Check follow-up triggered

✅ STEP 10: GITHUB
Repo Name:

ai-lead-scoring-crm-automation-n8n
README Content:
	• Problem 
	• Solution 
	• Workflow screenshot 
	• Setup steps 
Export from n8n:
→ Download JSON
→ Upload to GitHub

✅ STEP 11: DEPLOYMENT
Options:
	• n8n cloud (simple) 
	• self-host (Docker) 
Keep workflow:
✔ Active
✔ Webhook public

✅ STEP 12: CLIENT HANDOVER
Give:
	• Workflow JSON 
	• Setup guide 
	• Credentials list 
	• Demo video 

✅ STEP 13: CLIENT DEMO SCRIPT
Say:
	“When a lead comes, system checks CRM, scores it, sends messages, and follows up automatically.”

✅ STEP 14: CLIENT SIGN-OFF
Ask:
✔ Is scoring correct?
✔ Messages okay?
✔ Follow-up timing correct?
Get confirmation via:
	• Email or WhatsApp 

✅ STEP 15: CREDENTIALS REQUIRED
	• Zoho CRM access 
	• Gmail access 
	• Twilio account 

✅ STEP 16: SECURITY
✔ Never expose API keys
✔ Use OAuth only
✔ Limit webhook access

✅ STEP 17: COMPLETION CHECK
Project is DONE when:
✔ Lead auto processed
✔ CRM synced
✔ Messages sent
✔ Follow-up triggered
✔ No manual work needed

🔥 FINAL TRUTH
This workflow is:
✔ Strong beginner–intermediate level
✔ Portfolio ready
✔ Client demo ready



