# Streamadmin docker cron entry points
| Name | Features |
| --| --|
| *CronEntrypoint | DetailsServer, ClientAutoSuspend, ApiRequests, DynamicNotecards  | 
| WithBot| + BotcommandQ |
| AndExporter| + Excel info file (Hourly) |

*Required

so for all features you would have
"CronEntrypoint " + "WithBot" + "AndExporter"

or 

"CronEntrypoint " + "AndExporter"

or 

"CronEntrypoint " + "WithBot"

or 

"CronEntrypoint "

Example:
``
        command: [".docker/CronEntrypointWithBotAndExporter.sh"]
``