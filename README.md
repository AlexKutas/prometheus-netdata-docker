# Grafana Dashboards for Netdata

Collection of Grafana dashboards built for Netdata metrics exposed via Prometheus format.

## Included Dashboards

- `netdata_system_overview_v1.json`
  - Grafana title: `Netdata System Overview (v1)`
  - Grafana uid: `netdata-system-overview-v1`

## Dashboard Screenshot

![Netdata System Overview (v1)](netdata-system-overview-v1.png)

## Requirements

- Grafana 10+
- Prometheus datasource configured in Grafana
- Netdata metrics available in Prometheus format (or scraped by Prometheus)

## Import

1. Open Grafana -> Dashboards -> New -> Import.
2. Upload one of the JSON files from this repository.
3. Select your Prometheus datasource for `DS_PROMETHEUS`.
4. Save dashboard.

## Notes

- Dashboards use variable-based filtering by `instance`.

## Exported Metrics Used

### System Dashboard (`netdata_system_overview_v1.json`)

- **Overview**
  - `netdata_system_cpu_percentage_average`
  - `netdata_system_ram_MiB_average`
  - `netdata_disk_space_GiB_average`
  - `netdata_active_processors`
  - `netdata_system_load_load_average`
  - `netdata_info`
- **System**
  - `netdata_system_uptime_seconds_average`
  - `netdata_system_entropy_entropy_average`
  - `netdata_system_active_processes_processes_average`
  - `netdata_system_file_nr_used_files_average`
  - `netdata_system_io_KiB_persec_average`
  - `netdata_system_pgpgio_KiB_persec_average`
  - `netdata_system_cpu_some_pressure_percentage_average`
  - `netdata_system_memory_some_pressure_percentage_average`
  - `netdata_system_io_some_pressure_percentage_average`
- **Disks / Network / Processes**
  - `netdata_disk_io_KiB_persec_average`
  - `netdata_disk_ops_operations_persec_average`
  - `netdata_disk_await_milliseconds_operation_average`
  - `netdata_disk_util___of_time_working_average`
  - `netdata_disk_inodes_inodes_average`
  - `netdata_net_net_kilobits_persec_average`
  - `netdata_net_packets_packets_persec_average`
  - `netdata_net_errors_errors_persec_average`
  - `netdata_ipv4_packets_packets_persec_average`
  - `netdata_ipv4_errors_packets_persec_average`
  - `netdata_ipv6_packets_packets_persec_average`
  - `netdata_ipv6_errors_packets_persec_average`
  - `netdata_system_processes_state_processes_average`
  - `netdata_system_processes_processes_average`
  - `netdata_system_ipc_semaphores_semaphores_average`
  - `netdata_system_ipc_semaphore_arrays_arrays_average`
  - `netdata_ipc_semaphores_max`
  - `netdata_ipc_semaphores_arrays_max`
- **Apps / Users / Services**
  - `netdata_app_cpu_utilization_percentage_average`
  - `netdata_app_mem_usage_MiB_average`
  - `netdata_app_swap_usage_MiB_average`
  - `netdata_app_disk_physical_io_KiB_persec_average`
  - `netdata_app_threads_threads_average`
  - `netdata_app_fds_open_fds_average`
  - `netdata_app_uptime_seconds_average`
  - `netdata_user_cpu_utilization_percentage_average`
  - `netdata_usergroup_cpu_utilization_percentage_average`
  - `netdata_systemd_service_cpu_utilization_percentage_average`
  - `netdata_systemd_service_memory_ram_usage_MiB_average`
  - `netdata_systemd_service_pids_current_pids_average`
- **Cgroups / Docker / Anomaly**
  - `netdata_cgroup_cpu_percentage_average`
  - `netdata_cgroup_cpu_some_pressure_percentage_average`
  - `netdata_cgroup_memory_some_pressure_percentage_average`
  - `netdata_cgroup_io_some_pressure_percentage_average`
  - `netdata_cgroup_mem_MiB_average`
  - `netdata_cgroup_io_KiB_persec_average`
  - `netdata_cgroup_pids_current_pids_average`
  - `netdata_docker_container_state_state_average`
  - `netdata_docker_containers_state_containers_average`
  - `netdata_docker_containers_health_status_containers_average`
  - `netdata_docker_images_images_average`
  - `netdata_docker_images_size_bytes_average`
  - `netdata_anomaly_detection_ml_running_boolean_average`
  - `netdata_anomaly_detection_anomaly_rate_percentage_average`
  - `netdata_anomaly_detection_dimensions_dimensions_average`
  - `netdata_anomaly_detection_context_anomaly_rate_percentage_average`
  - `netdata_anomaly_detection_detector_events_status_average`

## Versioning

- `v1` files are stable baseline versions.
- New tuned/experimental versions should be added as separate JSON files instead of replacing stable files.

