---
'@ai-sdk/openai': patch
'@ai-sdk/azure': patch
'@ai-sdk/amazon-bedrock': patch
---

fix(openai): report the OpenAI Responses endpoint (also used by Azure and Bedrock Mantle Responses models) so telemetry can record its host and port
