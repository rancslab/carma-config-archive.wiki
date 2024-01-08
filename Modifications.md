Add a new folder for each vehicle's custom configuration. You will then symlink the respective folder on each vehicle's PC.

# File diff
- `ford_fusion_2016/VehicleConfigParams.yaml` and `ford_fusion_2016_calibration/identifiers/UniqueVehicleParams.yaml`
  - Metadata about vehicle.
- `ford_fusion_2016/docker-compose.yml`
  - Add additional driver containers.
- `ford_fusion_2016/drivers.launch`
  - Set which drivers to use and which to have mock.
- A myriad of sensor calibration files were also modified.