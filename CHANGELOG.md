# 0.7.0 (Nov 28, 2026)
* App CPU and memory charts follow the cluster's Container Insights setting (`container_insights_enabled` output of `aws-ecs` 0.5.0+). With Container Insights off, the charts are rebuilt from the free `AWS/ECS` `CPUUtilization` / `MemoryUtilization` metrics and the task definition's reservation; metric ids are unchanged. Clusters without the output behave as before.

# 0.6.0 (Oct 28, 2026)
* `log_reader` and `metrics_reader` outputs are no longer sensitive (upgraded `nullstone-modules/logs/aws` to `~> 0.3.0`), so stack members below Architect can view logs and metrics.

# 0.5.0 (Oct 2, 2026)
* Upgraded `nullstone-io/ns` provider to `~> 0.13.0`.
* Replaced `ns_env_variables` and `ns_secret_keys` with the layered `ns_env_layout`, `ns_env_values`, and `ns_env_platform_data` data sources to aggregate environment variables and secrets.
* Emitted the `env` platform data record, including the source of each variable and the Secrets Manager ARN of each managed secret.
* Upgraded capability scaffolding to emit `capability` on capability outputs and `cap_prefixes`.

# 0.4.2 (Sep 21, 2026)
* Set `propagate_tags = "SERVICE"` so tasks launched by the service carry the workspace tags.

# 0.4.1 (Jul 15, 2026)
* Added `image_repo_name` to capability `app_metadata`.

# 0.4.0 (Jun 19, 2026)
* Upgraded `nullstone-io/ns` provider to `~> 0.11.0`.
* Used `aws_tags` from `data.ns_workspace` to tag all resources via provider `default_tags`.
* Upgraded capability scaffolding to reduce conflicts.

# 0.3.1 (May 26, 2026)
* Use "latest" revision to trigger task via events.

# 0.3.0 (Mar 22, 2026)
* Migrated from AWS access keys to IAM roles for automation roles (push, deploy, log reader). 

# 0.2.3 (Mar 05, 2026)
* Upgrade to latest ns terraform provider to improve env var interpolation

# 0.2.2 (Jan 26, 2026)
* Fixed usage of deprecated attribute `aws_region.name`.

# 0.2.1 (Sep 29, 2025)
* Configure log retention via cluster configuration.

# 0.2.0 (Sep 22, 2025)
* Upgraded terraform providers.

# 0.1.24 (Aug 28, 2025)
* Fixed `var.memory` description.

# 0.1.23 (Aug 19, 2025)
* Fixed syntax constructing `linuxParameters`.

# 0.1.22 (Aug 19, 2025)
* Fixed kernel capabilities included in `linuxParameters`.

# 0.1.21 (Aug 18, 2025)
* Added support for `linuxParameters` in capabilities.

# 0.1.20 (Jul 31, 2025)
* Fixed linux kernel capabilities when none are specified.

# 0.1.19 (Jul 21, 2025)
* Upgraded all terraform providers to latest.

# 0.1.18 (Jul 09, 2025)
* Added `nullstone.io/version` tag to task definition.

# 0.1.17 (Apr 30, 2025)
* Configured main container with `pseudoTerminal`.

# 0.1.16 (Mar 31, 2025)
* Fixed `launch_type` injected into capabilities.

# 0.1.15 (Mar 31, 2025)
* Fixed contract for linux kernel capabilities from Nullstone capabilities.

# 0.1.14 (Mar 31, 2025)
* Fixed configuration of linux parameters.

# 0.1.13 (Mar 19, 2025)
* Added support for linux kernel capabilities from Nullstone capabilities.

# 0.1.12 (Jan 22, 2025)
* When an app secret is removed, it is immediately deleted from AWS secrets manager.

# 0.1.11 (Sep 16, 2024)
* Fixed removal of `ulimit` capability.

# 0.1.10 (Sep 16, 2024)
* Added `app/` prefix to cpu and memory metrics, so they are grouped on the dashboard.
* Added support for `ulimit` on main container definition from capability modules.

# 0.1.9 (Apr 29, 2024)
* Added `launch_type=EC2` to outputs.

# 0.1.8 (Apr 17, 2024)
* Fixed support for `volume.host_path` from capabilities.

# 0.1.7 (Apr 17, 2024)
* Added support for `volume.host_path` on ECS Task Definition.

# 0.1.6 (Mar 19, 2024)
* Upgrade terraform providers (aws -> `5.41.0`).

# 0.1.5 (Feb 14, 2024)
* Added GPU support.

# 0.1.4 (Feb 10, 2024)
* Added permissions to list image tags in image repository.

# 0.1.3 (Feb 06, 2024)
* Added support for metrics for capabilities.

# 0.1.2 (Jan 16, 2024)
* Added metrics outputs to enable real-time monitoring.

# 0.1.1 (Dec 28, 2023)
* Added support for "target-group" metric alarms.
* Added support for querying metric data from the log reader.

# 0.1.0 (Nov 03, 2023)
* Initial draft
