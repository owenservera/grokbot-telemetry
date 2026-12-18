# sandbox_telemetry_parse — 2026-12-18 07:20:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5572674 lines=12090
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5434 |
| `process_role_sample` | 5434 |
| `store_fuse_start` | 1212 |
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
| `chromeBrowserPssKb` | {'int': 5434} |
| `chromeGpuPssKb` | {'int': 5434} |
| `chromeOtherPssKb` | {'int': 5434} |
| `chromeProcesses` | {'int': 5434} |
| `chromeProfiles` | {'int': 5434} |
| `chromeRendererMaxPssKb` | {'int': 5434} |
| `chromeRendererPssKb` | {'int': 5434} |
| `chromeRenderers` | {'int': 5434} |
| `chromeTabs` | {'int': 5434} |
| `chromeTabsProbedProfiles` | {'int': 5434} |
| `chromeUtilityPssKb` | {'int': 5434} |
| `desktopPssKb` | {'int': 5434} |
| `hostPssKb` | {'int': 5434} |
| `kind` | {'str': 5434} |
| `memAvailableKb` | {'int': 5434} |
| `memTotalKb` | {'int': 5434} |
| `otherPssKb` | {'int': 5434} |
| `processes` | {'int': 5434} |
| `pssFallbackProcesses` | {'int': 5434} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5434} |
| `boundedLogPssKb` | {'int': 5434} |
| `boxNodeOtherPssKb` | {'int': 5434} |
| `cookiePersistPssKb` | {'int': 5434} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5434} |
| `execDaemonWindowProcesses` | {'int': 5434} |
| `execDaemonWindowPssKb` | {'int': 5434} |
| `kind` | {'str': 5434} |
| `playwrightServerPssKb` | {'int': 5434} |
| `playwrightWorkerPssKb` | {'int': 5434} |
| `sandHostPssKb` | {'int': 5434} |
| `sessionSyncPssKb` | {'int': 5434} |
| `supervisorPssKb` | {'int': 5434} |
| `uaGovernorPssKb` | {'int': 5434} |
| `unrecognizedNodeProcesses` | {'int': 5434} |
| `unrecognizedNodePssKb` | {'int': 5434} |
| `webBotAuthPssKb` | {'int': 5434} |
| `windowRouterPssKb` | {'int': 5434} |
| `xfcePanelPssKb` | {'int': 5434} |
| `xvfbPssKb` | {'int': 5434} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1212} |
| `kind` | {'str': 1212} |
| `source` | {'str': 1212} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5434 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
