The video plugin's ataraxis-video-system MCP server covers camera discovery and GenICam configuration, test recording
sessions, and batch frame timestamp processing through prepare_log_processing_batch_tool, then
execute_log_processing_jobs_tool. The axvs CLI refuses AI agent calls to the commands these tools replace. When one of
these tools is missing from your tool list, load it by name through ToolSearch. The video:pipeline skill is the entry
point for this work.
