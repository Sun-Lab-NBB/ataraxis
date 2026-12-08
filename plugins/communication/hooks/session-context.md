The communication plugin's ataraxis-communication-interface MCP server covers microcontroller discovery, MQTT broker
checks, extraction configuration, and batch log processing through prepare_log_processing_batch_tool, then
execute_log_processing_jobs_tool. The axci CLI refuses AI agent calls to the commands these tools replace. When one of
these tools is missing from your tool list, load it by name through ToolSearch. The communication:pipeline skill is the
entry point for this work.
