# sandbox_telemetry_parse — 2026-12-17 16:28:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4917189 lines=10679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4794 |
| `process_role_sample` | 4794 |
| `store_fuse_start` | 1081 |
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
| `chromeBrowserPssKb` | {'int': 4794} |
| `chromeGpuPssKb` | {'int': 4794} |
| `chromeOtherPssKb` | {'int': 4794} |
| `chromeProcesses` | {'int': 4794} |
| `chromeProfiles` | {'int': 4794} |
| `chromeRendererMaxPssKb` | {'int': 4794} |
| `chromeRendererPssKb` | {'int': 4794} |
| `chromeRenderers` | {'int': 4794} |
| `chromeTabs` | {'int': 4794} |
| `chromeTabsProbedProfiles` | {'int': 4794} |
| `chromeUtilityPssKb` | {'int': 4794} |
| `desktopPssKb` | {'int': 4794} |
| `hostPssKb` | {'int': 4794} |
| `kind` | {'str': 4794} |
| `memAvailableKb` | {'int': 4794} |
| `memTotalKb` | {'int': 4794} |
| `otherPssKb` | {'int': 4794} |
| `processes` | {'int': 4794} |
| `pssFallbackProcesses` | {'int': 4794} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4794} |
| `boundedLogPssKb` | {'int': 4794} |
| `boxNodeOtherPssKb` | {'int': 4794} |
| `cookiePersistPssKb` | {'int': 4794} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4794} |
| `execDaemonWindowProcesses` | {'int': 4794} |
| `execDaemonWindowPssKb` | {'int': 4794} |
| `kind` | {'str': 4794} |
| `playwrightServerPssKb` | {'int': 4794} |
| `playwrightWorkerPssKb` | {'int': 4794} |
| `sandHostPssKb` | {'int': 4794} |
| `sessionSyncPssKb` | {'int': 4794} |
| `supervisorPssKb` | {'int': 4794} |
| `uaGovernorPssKb` | {'int': 4794} |
| `unrecognizedNodeProcesses` | {'int': 4794} |
| `unrecognizedNodePssKb` | {'int': 4794} |
| `webBotAuthPssKb` | {'int': 4794} |
| `windowRouterPssKb` | {'int': 4794} |
| `xfcePanelPssKb` | {'int': 4794} |
| `xvfbPssKb` | {'int': 4794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1081} |
| `kind` | {'str': 1081} |
| `source` | {'str': 1081} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4794 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
