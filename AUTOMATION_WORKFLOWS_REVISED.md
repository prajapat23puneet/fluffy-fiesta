# N8N Automation Workflows - REVISED

## Workflow Architecture Overview

```
Content Generation → Storage → Distribution → Manual DM Engagement → Analytics
```

**Automation ceiling: 50-60%** (REVISED from 70%)

**Critical:** Cannot automate DM engagement (70% of revenue)

---

## Core Principle

**Automate:** Posting, scheduling, analytics, organization
**Manual:** DMs, custom interpretation, quality control, personality

**Time saved:** 10-12 hrs/week on routine tasks
**Time required:** 6-8 hrs/week on DMs (cannot automate)

---

## Workflow 1: Daily Content Generation

**Trigger:** Schedule (2 AM IST)
**Frequency:** Daily
**Output:** 5-7 images ready for review

### Nodes:

1. **Schedule Trigger**
   - Cron: `0 2 * * *`

2. **ChatGPT: Generate Prompts**
   - Model: gpt-4o-mini
   - System prompt:
     ```
     You are a prompt engineer for Stable Diffusion. Generate 5 varied prompts for an AI influencer character named [NAME].
     
     Character: Indian woman, 24-28, [specific details]
     Style: Realistic photography, professional quality
     Variety: Different poses, outfits, settings
     
     Return JSON array:
     [
       {"prompt": "...", "negative": "...", "scene_type": "casual/fitness/glam"},
       ...
     ]
     ```

3. **Loop Over Prompts**

4. **HTTP Request: SD API**
   - URL: `http://host.docker.internal:7860/sdapi/v1/txt2img`
   - Body:
     ```json
     {
       "prompt": "{{$json.prompt}}, masterpiece, best quality, ultra detailed, 8k",
       "negative_prompt": "{{$json.negative}}, bad anatomy, low quality, deformed",
       "steps": 30,
       "cfg_scale": 7,
       "width": 768,
       "height": 1024,
       "sampler_name": "DPM++ 2M Karras",
       "seed": -1
     }
     ```

5. **Process & Save Image**
   - Path: `C:\AI-Influencer\content-library\ready-to-post\{{$json.filename}}`

6. **Airtable: Log Content**
   - Fields: Filename, Scene Type, Date, Posted: false

**Time saved:** 8 hrs/week → 2 hrs/week (manual review)

---

## Workflow 2: Smart Social Posting

**Trigger:** Schedule (Multiple times daily)
**Frequency:** Reddit 2x/day, Twitter 3x/day

### Nodes:

1. **Schedule Trigger**
   - Reddit: 10 AM, 8 PM EST
   - Cron: `0 10,20 * * *` UTC

2. **Airtable: Get Unposted Content**
   - Filter: Posted = false
   - Limit: 1
   - Sort: Random or rotation

3. **Read Binary File**

4. **ChatGPT: Generate Caption**
   - Context-appropriate for platform

5. **Reddit API: Create Post**
   - Subreddit: Rotation (r/IndianBabes, r/BrownHotties, etc.)
   - Title: Generated caption
   - Image: Binary file

6. **Airtable: Update Record**
   - Posted: true
   - Platform: Reddit
   - Post URL: Save for analytics

**Time saved:** 5 hrs/week → 0.5 hrs/week (verification)

---

## Workflow 3: DM Keyword Detection (NOT Auto-Response)

**Trigger:** Webhook (if Fanvue supports)
**Note:** Fanvue has limited API - may need email triggers

**IMPORTANT:** This flags DMs, does NOT auto-respond

### Nodes:

1. **Email Trigger** (Fanvue sends email on DM)
   - IMAP: Gmail
   - Filter: From Fanvue

2. **Parse Email**
   - Extract: Username, message preview

3. **Keyword Detection**
   ```javascript
   const message = items[0].json.message_preview.toLowerCase();
   
   const keywords = {
     pricing: ['price', 'cost', 'how much', 'menu'],
     custom: ['custom', 'personal', 'request', 'special'],
     greeting: ['hi', 'hey', 'hello', 'thanks for sub'],
     urgent: ['refund', 'problem', 'issue', 'unhappy']
   };
   
   // Categorize and flag
   let category = 'manual_review';
   let priority = 'normal';
   
   for (let [cat, words] of Object.entries(keywords)) {
     if (words.some(word => message.includes(word))) {
       category = cat;
       if (cat === 'urgent') priority = 'high';
       break;
     }
   }
   
   return [{json: {
     category: category,
     priority: priority,
     username: items[0].json.username,
     message_preview: message
   }}];
   ```

4. **Notion: Create Task**
   - Database: DM Queue
   - Fields: Category, Priority, Username, Preview
   - **No auto-response sent**

5. **If Priority = High: Send Notification**
   - Email/SMS to you
   - Check immediately

**Purpose:** Organize DM queue, prioritize responses
**YOU still respond manually** (70% of revenue, needs personality)

---

## Workflow 4: Custom Request Pipeline

**Trigger:** Manual (you approve request)

### Nodes:

1. **Manual Trigger**
   - Input fields:
     - Request description
     - Customer username
     - Price agreed
     - Deadline

2. **ChatGPT: Generate SD Prompts**
   - Convert request to 5-8 SD prompts
   - Variety in angles/poses

3. **Loop: Generate Images**
   - SD API
   - Higher quality settings:
     - Steps: 40-50
     - CFG: 8-9
     - Resolution: 1024x1536

4. **Save to Custom Folder**
   - Path: `C:\AI-Influencer\content-library\custom-requests\{{$json.username}}\`

5. **Notion: Update Task**
   - Status: Generated - Awaiting Review

6. **[Manual]** Review images, select best

7. **[Manual]** Deliver via Fanvue DM

8. **Notion: Mark Complete**
   - Revenue: {{price}}
   - Date completed

**Time saved:** 3 hrs → 1 hr (generation automated, review/delivery manual)

---

## Workflow 5: Analytics & Reporting

**Trigger:** Schedule (Weekly, Sunday 10 PM IST)

### Nodes:

1. **Airtable: Get Week's Posts**
   - Last 7 days

2. **Reddit API: Get Post Stats**
   - For each URL
   - Fetch: upvotes, comments, ratio

3. **Calculate Metrics**
   ```javascript
   const posts = items;
   const totalPosts = posts.length;
   const totalUpvotes = posts.reduce((sum, p) => sum + p.json.upvotes, 0);
   const avgEngagement = totalUpvotes / totalPosts;
   const bestPost = posts.sort((a,b) => b.json.upvotes - a.json.upvotes)[0];
   
   return [{
     json: {
       week: new Date().toISOString().slice(0,10),
       total_posts: totalPosts,
       total_upvotes: totalUpvotes,
       avg_engagement: avgEngagement,
       best_post_title: bestPost.json.title,
       best_post_upvotes: bestPost.json.upvotes
     }
   }];
   ```

4. **Notion: Create Weekly Report**
   - Database: Analytics

5. **ChatGPT: Generate Insights**
   - Analyze metrics
   - Suggest improvements

6. **Email Report**
   - To: You
   - Summary + insights

**Time saved:** 2 hrs/week → 0 hrs (fully automated)

---

## Workflow 6: Content Backlog Monitor

**Trigger:** Daily (10 AM IST)

### Purpose: Ensure 7 days content ready

### Nodes:

1. **Airtable: Count Unposted Content**

2. **If Count < 20:**
   - Trigger Workflow 1 (extra batch)

3. **Notion: Log Status**

**Time saved:** 30 min/week (prevents panic)

---

## API Integration Reference

### ChatGPT API
- Key: https://platform.openai.com/api-keys
- Pricing: ~$0.002/request (gpt-4o-mini)
- Budget: ₹800/month

### Reddit API
- Rate limit: 60 req/min
- Post limit: 1 post/10 min per subreddit
- Rotate subreddits

### Fanvue/Fansly
- **No official API**
- Workarounds:
  - Email triggers
  - Browser automation (complex)
  - **Manual uploads most reliable**

**Reality:** Fanvue content posting likely manual (5-10 min/day)

---

## Automation ROI Calculator (REVISED)

**Time saved per week:**
- Content generation: 8 hrs → 2 hrs (review)
- Posting (Reddit/Twitter): 5 hrs → 0.5 hrs
- Analytics: 2 hrs → 0 hrs
- Organization: 2 hrs → 0 hrs

**Total saved: 12-14 hrs/week**

**Time still required:**
- DM engagement: 6-8 hrs/week (CANNOT automate)
- Custom requests: 2-3 hrs/week (manual)
- Quality control: 1-2 hrs/week (manual)

**Net time: 15-20 hrs/week** (sustainable)

**Cost:**
- OpenAI API: ₹800/month
- Server: $0 (local)

**Revenue enabled:** ₹1-1.3L/month

**ROI:** 125-160x return

---

## Critical Automation Rules (REVISED)

### NEVER automate:
- **DM responses** (70% of revenue, needs personality)
- Custom content interpretation
- Pricing negotiations
- Complaint resolution
- Quality control (image selection)
- Upselling conversations

### ALWAYS automate:
- Scheduled content posting
- Content generation
- File organization
- Performance tracking
- Backlog monitoring

### SOMETIMES automate (with manual override):
- Caption generation (review before post)
- DM categorization (flag only, don't respond)
- Content selection (you approve final)

---

## Backup & Recovery

### Daily Backups (Automated):
```powershell
# N8N workflows
docker exec n8n n8n export:workflow --all --output=/data/backup.json

# Copy to safe location
Copy-Item n8n_data/backup.json C:\Backups\n8n\$(Get-Date -Format 'yyyy-MM-dd').json
```

### Weekly:
- Content library → External drive
- Airtable → CSV export
- Notion → Markdown export

### Recovery time:
- N8N: 1 hour (reimport)
- SD: 2 hours (redownload models)
- Content: Depends on backup size

---

## Scaling: 2nd Character

**When:** Consistently ₹1.5L+/month

**Strategy:**
1. Duplicate all workflows
2. Change character details
3. Different subreddits
4. Same infrastructure
5. **Time: +10-12 hrs/week**
6. **Revenue: +₹60-90k/month**

**Additional cost:** Minimal (same server)

---

## Key Differences from Original

| Original | Revised |
|----------|---------|
| 70% automation | **50-60% automation** |
| Auto-DM responses | **Flag only, manual response** |
| OnlyFans workflows | **Fanvue (limited API)** |
| 10 hrs/week time | **15-20 hrs/week** |

**Bottom line:** Automation handles routine. You handle revenue-generating activities (DMs).

---

## Reality Check

**Automation CAN do:**
✅ Generate content 24/7
✅ Post on schedule
✅ Track analytics
✅ Organize files
✅ Flag urgent DMs

**Automation CANNOT do:**
❌ Build relationships (DMs)
❌ Understand custom requests
❌ Upsell naturally
❌ Handle complaints with empathy
❌ Create personality (70% of revenue)

**Your competitive advantage = Automation for efficiency + Manual engagement for revenue**

Execute. Automate what's routine. Engage where it matters. Succeed. 🚀
