# Setup Instructions

## Prerequisites

- n8n instance running
- Notion API access
- Postgres database
- OpenAI/Claude API key
- Telegram bot token
- Google Custom Search API key
- SerpApi key (optional)
- Reddit OAuth credentials (optional)

## Installation Steps

### 1. Clone Repository
```bash
git clone https://github.com/Unlimited-Lawal/marketing-automation-phase1-workflow.git
cd marketing-automation-phase1-workflow
```

### 2. Import Workflow into n8n
1. Open your n8n instance
2. Click "New" → "Workflow"
3. Click "Import from file"
4. Select `workflow.json`
5. Click "Import"

### 3. Configure Credentials

#### Notion
- Go to workflow settings
- Add Notion credential
- Paste Notion API token
- Set database ID

#### OpenAI/Claude
- Add OpenAI credential
- Paste API key
- Model: gpt-4-1-mini

#### Postgres
- Add Postgres credential
- Host: your-db-host
- Port: 5432
- Database: your-db-name
- User: your-user
- Password: your-password

#### Telegram
- Add Telegram credential
- Bot token: your-bot-token
- Chat ID: your-chat-id

#### Google Custom Search
- Add Google Custom Search credential
- API key: your-api-key
- Search engine ID: your-search-engine-id

#### SerpApi (optional)
- Add SerpApi credential
- API key: your-api-key

#### Reddit (optional)
- Add Reddit OAuth credential
- Client ID: your-client-id
- Client Secret: your-client-secret

### 4. Configure Database

Create required tables:

```sql
CREATE TABLE businesses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  notion_page_id VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  context_bundle JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE workflow_runs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES businesses(id),
  status VARCHAR(50),
  context_bundle JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_businesses_notion_page_id ON businesses(notion_page_id);
CREATE INDEX idx_workflow_runs_business_id ON workflow_runs(business_id);
```

### 5. Activate Workflow

1. Open the imported workflow
2. Click "Activate" button
3. Workflow is now live and ready to receive chat messages

## Testing

### Manual Test
1. Send a chat message with a valid Notion page ID
2. Monitor workflow execution in n8n
3. Check Postgres for created records
4. Verify Telegram notification received

### Sample Notion Page ID
```
abc123def456ghi789jkl012
```

## Troubleshooting

### Workflow fails at Notion step
- Verify Notion API token is valid
- Check database ID is correct
- Ensure Notion page exists

### Postgres connection error
- Verify connection string
- Check database credentials
- Ensure tables are created

### Telegram notification not sent
- Verify bot token is correct
- Check chat ID is valid
- Ensure bot has permission to send messages

### Reddit discovery fails
- Check Reddit OAuth credentials
- Verify SerpApi key if using fallback
- Check API rate limits

## Support

For issues, contact the development team or open an issue on GitHub.
