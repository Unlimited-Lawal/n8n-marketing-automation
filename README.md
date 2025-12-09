# Marketing Automation Phase 1 - Intake & Seed Expansion Workflow

Complete n8n workflow for Phase 1 of the Marketing Automation system, handling business profile collection, founder profiling, competitor input, workflow initialization, and seed expansion.

## Overview

This workflow automates the complete Phase 1 intake process through a single chat-triggered execution:

- **Step 1.1**: Business Profile Collection (21 fields)
- **Step 1.2**: Founder Profile Collection (9 fields)
- **Step 1.3**: Competitor Input Collection (3 fields)
- **Step 1.4**: Workflow Initialization (Postgres + Telegram)
- **Step 1.5**: Seed Expansion (AI keyword generation + community discovery)

## Workflow Architecture

### Trigger
- **Chat Trigger**: User sends Notion page ID via chat message

### Data Processing Pipeline
1. Extract Notion page ID from chat message
2. Fetch page from Notion Intake Database (single API call)
3. Extract business profile (21 fields)
4. Extract founder profile (9 fields)
5. Derive constraints (8 derived fields)
6. Extract competitor input (3 fields)
7. Validate required fields (Name, Problem Solved, Target Customer)
8. Compile intake bundle
9. Create/update business record in Postgres
10. Create workflow_run record in Postgres
11. Send Telegram notification to founder
12. Extract intake bundle for Step 1.5
13. AI keyword expansion (using gpt-4-1-mini)
14. Keyword deduplication (fuzzy matching with 90% threshold)
15. Reddit subreddit discovery (OAuth with SerpApi fallback)
16. Google Custom Search for communities
17. Generate Twitter search configuration
18. Compile research seeds
19. Update Postgres with research seeds
20. Return success output

### Error Handling
- Error Handler node catches validation failures
- Errors are logged and workflow completes gracefully

## Node Breakdown

### Phase 1.1: Business Profile Collection
- **When chat message received**: Chat trigger
- **Extract Page ID**: Parse message for Notion page ID
- **Get a database page**: Fetch page from Notion
- **Extract Business Properties**: Extract 21 business fields
- **Validate Required Fields**: Validate critical fields

### Phase 1.2: Founder Profile Collection
- **Extract Founder Properties**: Extract 9 founder fields
- **Apply Defaults**: Set default values
- **Derive Constraints**: Create 8 constraint fields

### Phase 1.3: Competitor Input Collection
- **Extract Competitor Data**: Extract 3 competitor fields
- **Structure Competitor Input**: Format competitor data

### Phase 1.4: Workflow Initialization
- **Compile intake_bundle**: Merge all data
- **Create/Update Business Record**: Postgres upsert
- **Create workflow_run Record**: Postgres insert
- **Send Telegram Notification**: Notify founder
- **Prepare Phase 1.5 Output**: Structure output

### Phase 1.5: Seed Expansion
- **Extract intake_bundle for Step 1.5**: Prepare data
- **AI Keyword Expansion**: Claude/GPT generates keywords
- **Keyword Deduplication**: Fuzzy matching (90% threshold)
- **Reddit Subreddit Discovery**: OAuth with SerpApi fallback
- **Check Reddit Auth Status**: Conditional routing
- **Google Custom Search**: Find communities
- **Process Reddit Results**: Parse subreddits
- **Process Google Results**: Parse communities
- **Generate Twitter Config**: Create search queries
- **Compile Research Seeds**: Merge all results
- **Update Postgres with Research Seeds**: Store results

## Configuration Requirements

### API Credentials
- **Notion**: Notion API token and database ID
- **OpenAI/Claude**: API key for gpt-4-1-mini
- **Reddit**: OAuth credentials (optional - SerpApi fallback available)
- **Google**: Custom Search API key
- **SerpApi**: API key for Reddit fallback
- **Telegram**: Bot token and chat ID

### Database
- **Postgres**: Connection string and credentials
- **Tables**: 
  - `businesses` (with notion_page_id, context_bundle JSONB)
  - `workflow_runs` (with status, context_bundle JSONB)

## Data Structures

### Business Profile (21 fields)
```json
{
  "name": "string",
  "problem_solved": "string",
  "target_customer": "string",
  "description": "string",
  "industry_primary": "string",
  "industry_secondary": "string",
  "business_stage": "string",
  "revenue_model": "string",
  "geographic_focus": "string",
  "team_size": "number",
  "founded_year": "number",
  "website": "string",
  "linkedin_url": "string",
  "twitter_handle": "string",
  "key_features": "array",
  "differentiators": "array",
  "target_market_size": "string",
  "competitive_advantage": "string",
  "founder_suggested_keywords": "array",
  "additional_context": "string",
  "notion_page_id": "string"
}
```

### Founder Profile (9 fields)
```json
{
  "skills": "array",
  "hours_per_week": "number",
  "monthly_budget": "string",
  "network": "string",
  "social_handles": "string",
  "risk_tolerance": "string",
  "personal_brand_preference": "string",
  "timeline": "string",
  "previous_attempts": "string",
  "customer_conversations": "string"
}
```

### Constraints (8 fields)
```json
{
  "budget_level": "string",
  "time_constrained": "boolean",
  "has_relevant_skills": "boolean",
  "has_social_presence": "boolean",
  "risk_level": "string",
  "prefers_personal_brand": "boolean",
  "has_prior_attempts": "boolean",
  "has_customer_insights": "boolean"
}
```

### Research Seeds
```json
{
  "expanded_seed_keywords": "array",
  "seed_communities": {
    "subreddits": "array",
    "other_communities": "array",
    "twitter_search_config": "object"
  },
  "ready_search_queries": "array",
  "metadata": "object"
}
```

## Fuzzy Matching Algorithm

The Keyword Deduplication node uses **Levenshtein Distance** with a **90% similarity threshold**:

- **Algorithm**: Levenshtein Distance (edit distance)
- **Threshold**: > 0.9 (90% similarity)
- **Formula**: `similarity = (longer_length - edit_distance) / longer_length`

### Examples
- "customer acquisition" vs "customer aqusition" → 95% → DUPLICATE
- "email marketing" vs "email marketting" → 94% → DUPLICATE
- "social media" vs "social networking" → 59% → KEEP BOTH

## Deployment

### Import into n8n
1. Open n8n instance
2. Create new workflow
3. Click "Import from file"
4. Select `workflow.json`
5. Configure all credentials
6. Activate workflow

### Environment Variables
```bash
N8N_INSTANCE_URL=https://your-n8n-instance.app.n8n.cloud
N8N_API_KEY=your-api-key
```

## Workflow Execution Flow

```
Chat message with Notion page ID
    ↓
Extract Page ID
    ↓
Fetch from Notion (single API call)
    ↓
Extract Business Properties (21 fields)
    ↓
Extract Founder Properties (9 fields)
    ↓
Derive Constraints (8 fields)
    ↓
Extract Competitor Data (3 fields)
    ↓
Validate Required Fields
    ↓
Compile intake_bundle
    ↓
Create/Update Business & workflow_run Records (Postgres)
    ↓
Send Telegram Notification
    ↓
Prepare Phase 1.5 Output
    ↓
Extract intake_bundle for Step 1.5
    ↓
AI Keyword Expansion (gpt-4-1-mini)
    ↓
Keyword Deduplication (fuzzy matching)
    ↓ (parallel)
Reddit Subreddit Discovery ──→ Check Auth Status
                                 ├─ Success → Process Results
                                 └─ Failure → SerpApi Fallback → Process Results
Google Custom Search ──────────→ Process Results
    ↓
Generate Twitter Config
    ↓
Compile Research Seeds
    ↓
Update Postgres with Research Seeds
    ↓
Success Output
```

## Error Handling

- **Error Handler**: No-Op node that catches validation failures
- **Error Connections**: From "Prepare Phase 1.5 Output" and "Update Postgres with Research Seeds"
- **Error Logging**: Implicit logging via n8n's error tracking

## Version History

- **v40**: Error Handler configured
- **v39**: AI Agent node configured for keyword expansion
- **v38**: Step 1.5 Seed Expansion integrated
- **v31**: Complete Phase 1.1-1.5 workflow
- **v22**: Step 1.4 Workflow Initialization added
- **v20**: Step 1.3 Competitor Input added
- **v16**: Step 1.2 Founder Profile added
- **v13**: Step 1.1 Business Profile completed

## License

Proprietary - Marketing Automation System

## Support

For issues or questions, contact the development team.
