# sandbox_telemetry_parse — 2026-12-17 05:19:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4393237 lines=9560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4283 |
| `process_role_sample` | 4283 |
| `store_fuse_start` | 984 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4283} |
| `chromeGpuPssKb` | {'int': 4283} |
| `chromeOtherPssKb` | {'int': 4283} |
| `chromeProcesses` | {'int': 4283} |
| `chromeProfiles` | {'int': 4283} |
| `chromeRendererMaxPssKb` | {'int': 4283} |
| `chromeRendererPssKb` | {'int': 4283} |
| `chromeRenderers` | {'int': 4283} |
| `chromeTabs` | {'int': 4283} |
| `chromeTabsProbedProfiles` | {'int': 4283} |
| `chromeUtilityPssKb` | {'int': 4283} |
| `desktopPssKb` | {'int': 4283} |
| `hostPssKb` | {'int': 4283} |
| `kind` | {'str': 4283} |
| `memAvailableKb` | {'int': 4283} |
| `memTotalKb` | {'int': 4283} |
| `otherPssKb` | {'int': 4283} |
| `processes` | {'int': 4283} |
| `pssFallbackProcesses` | {'int': 4283} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4283} |
| `boundedLogPssKb` | {'int': 4283} |
| `boxNodeOtherPssKb` | {'int': 4283} |
| `cookiePersistPssKb` | {'int': 4283} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4283} |
| `execDaemonWindowProcesses` | {'int': 4283} |
| `execDaemonWindowPssKb` | {'int': 4283} |
| `kind` | {'str': 4283} |
| `playwrightServerPssKb` | {'int': 4283} |
| `playwrightWorkerPssKb` | {'int': 4283} |
| `sandHostPssKb` | {'int': 4283} |
| `sessionSyncPssKb` | {'int': 4283} |
| `supervisorPssKb` | {'int': 4283} |
| `uaGovernorPssKb` | {'int': 4283} |
| `unrecognizedNodeProcesses` | {'int': 4283} |
| `unrecognizedNodePssKb` | {'int': 4283} |
| `webBotAuthPssKb` | {'int': 4283} |
| `windowRouterPssKb` | {'int': 4283} |
| `xfcePanelPssKb` | {'int': 4283} |
| `xvfbPssKb` | {'int': 4283} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 984} |
| `kind` | {'str': 984} |
| `source` | {'str': 984} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4283 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
