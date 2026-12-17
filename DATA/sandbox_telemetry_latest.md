# sandbox_telemetry_parse — 2026-12-17 12:09:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4724912 lines=10262
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4607 |
| `process_role_sample` | 4607 |
| `store_fuse_start` | 1038 |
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
| `chromeBrowserPssKb` | {'int': 4607} |
| `chromeGpuPssKb` | {'int': 4607} |
| `chromeOtherPssKb` | {'int': 4607} |
| `chromeProcesses` | {'int': 4607} |
| `chromeProfiles` | {'int': 4607} |
| `chromeRendererMaxPssKb` | {'int': 4607} |
| `chromeRendererPssKb` | {'int': 4607} |
| `chromeRenderers` | {'int': 4607} |
| `chromeTabs` | {'int': 4607} |
| `chromeTabsProbedProfiles` | {'int': 4607} |
| `chromeUtilityPssKb` | {'int': 4607} |
| `desktopPssKb` | {'int': 4607} |
| `hostPssKb` | {'int': 4607} |
| `kind` | {'str': 4607} |
| `memAvailableKb` | {'int': 4607} |
| `memTotalKb` | {'int': 4607} |
| `otherPssKb` | {'int': 4607} |
| `processes` | {'int': 4607} |
| `pssFallbackProcesses` | {'int': 4607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4607} |
| `boundedLogPssKb` | {'int': 4607} |
| `boxNodeOtherPssKb` | {'int': 4607} |
| `cookiePersistPssKb` | {'int': 4607} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4607} |
| `execDaemonWindowProcesses` | {'int': 4607} |
| `execDaemonWindowPssKb` | {'int': 4607} |
| `kind` | {'str': 4607} |
| `playwrightServerPssKb` | {'int': 4607} |
| `playwrightWorkerPssKb` | {'int': 4607} |
| `sandHostPssKb` | {'int': 4607} |
| `sessionSyncPssKb` | {'int': 4607} |
| `supervisorPssKb` | {'int': 4607} |
| `uaGovernorPssKb` | {'int': 4607} |
| `unrecognizedNodeProcesses` | {'int': 4607} |
| `unrecognizedNodePssKb` | {'int': 4607} |
| `webBotAuthPssKb` | {'int': 4607} |
| `windowRouterPssKb` | {'int': 4607} |
| `xfcePanelPssKb` | {'int': 4607} |
| `xvfbPssKb` | {'int': 4607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1038} |
| `kind` | {'str': 1038} |
| `source` | {'str': 1038} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
