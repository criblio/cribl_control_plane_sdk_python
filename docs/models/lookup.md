# Lookup


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `file`                                                               | *str*                                                                | :heavy_check_mark:                                                   | File name of the deployed lookup.                                    |
| `version`                                                            | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | Version of the lookup file currently staged for deployment.          |
| `deployed_version`                                                   | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | Version of the lookup file currently deployed on the Worker or Node. |
| `deploy_mode`                                                        | [Optional[models.DeployMode]](../models/deploymode.md)               | :heavy_minus_sign:                                                   | Deploy mode configured on the lookup file.                           |