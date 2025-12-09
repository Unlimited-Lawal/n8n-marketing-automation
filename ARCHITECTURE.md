# Workflow Architecture

## Overview

The Phase 1 workflow is designed as a single, comprehensive intake process that:
1. Collects business information from Notion
2. Extracts and validates data
3. Initializes workflow tracking in Postgres
4. Discovers relevant communities and keywords
5. Returns complete intake bundle for Phase 2

## Design Principles

### Single API Call
- Only one Notion API call per workflow execution
- All data extracted from single page fetch
- Reduces latency and API costs

### Graceful Degradation
- Reddit OAuth optional with SerpApi fallback
- Competitor input optional
- Workflow completes even if some steps fail

### Data Integrity
- Validation at multiple points
- Error handling throughout
- Postgres transactions ensure consistency

### Scalability
- Parallel processing for API calls
- Efficient keyword deduplication
- Minimal database operations

## Data Flow

### Input
```
Chat message containing Notion page ID
```

### Processing
1. Extract page ID from message
2. Fetch page from Notion
3. Parse and extract all fields
4. Validate required fields
5. Create database records
6. Generate keywords
7. Discover communities
8. Compile results

### Output
```json
{
  "workflow_run_id": "uuid",
  "business_id": "uuid",
  "intake_bundle": {
    "business_profile": {...},
    "founder_profile": {...},
    "constraints": {...},
    "competitor_input": {...},
    "research_seeds": {...}
  }
}
```

## Node Categories

### Trigger Nodes
- Chat Trigger: Initiates workflow from chat message

### Data Extraction Nodes
- Extract Page ID: Parse message
- Get a database page: Fetch from Notion
- Extract Business Properties: Parse business data
- Extract Founder Properties: Parse founder data
- Extract Competitor Data: Parse competitor data

### Processing Nodes
- Validate Required Fields: Ensure data quality
- Derive Constraints: Create derived fields
- Structure Competitor Input: Format data
- Compile intake_bundle: Merge all data
- AI Keyword Expansion: Generate keywords
- Keyword Deduplication: Remove duplicates

### Integration Nodes
- Create/Update Business Record: Postgres upsert
- Create workflow_run Record: Postgres insert
- Update Postgres with Research Seeds: Postgres update
- Send Telegram Notification: Send message
- Reddit Subreddit Discovery: API call
- Google Custom Search: API call

### Output Nodes
- Success Output: Return results
- Error Handler: Handle failures

## Error Handling Strategy

### Validation Errors
- Caught by "Validate Required Fields" node
- Routed to Error Handler
- Workflow completes with error status

### API Errors
- Caught by individual API nodes
- Logged implicitly
- Fallback options available (e.g., SerpApi for Reddit)

### Database Errors
- Caught by Postgres nodes
- Logged and reported
- Workflow continues

## Performance Considerations

### Optimization Techniques
1. **Single Notion fetch**: Reduces API calls
2. **Parallel processing**: Reddit and Google searches run simultaneously
3. **Fuzzy matching**: Efficient keyword deduplication
4. **Batch operations**: Postgres upserts minimize queries

### Expected Execution Time
- Total: 30-60 seconds
- Notion fetch: 1-2 seconds
- AI keyword expansion: 5-10 seconds
- Community discovery: 10-20 seconds
- Database operations: 2-5 seconds

## Extensibility

### Adding New Fields
1. Add field to Notion page
2. Update extraction code node
3. Add to output structure
4. Deploy new version

### Adding New Community Sources
1. Create new API integration node
2. Add to parallel processing section
3. Update result compilation node
4. Test and deploy

### Changing Validation Rules
1. Update "Validate Required Fields" node
2. Modify validation logic
3. Test with sample data
4. Deploy

## Security Considerations

### Credentials
- All API keys stored in n8n credentials
- Never commit credentials to repository
- Use environment variables for deployment

### Data Protection
- Notion page ID extracted from message
- Business data stored in Postgres
- Sensitive fields marked in code

### Error Logging
- Errors logged without exposing credentials
- Error messages sanitized
- Logs stored securely

## Monitoring

### Key Metrics
- Workflow execution time
- Success/failure rate
- API call counts
- Database query performance

### Alerts
- Failed executions
- Slow performance
- API errors
- Database connection issues

### Logging
- Execution logs in n8n
- Error logs in Postgres
- API call logs
- Performance metrics
