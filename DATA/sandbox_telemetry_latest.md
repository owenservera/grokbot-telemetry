# sandbox_telemetry_parse — 2026-12-17 12:20:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4733148 lines=10280
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4615 |
| `process_role_sample` | 4615 |
| `store_fuse_start` | 1040 |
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
| `chromeBrowserPssKb` | {'int': 4615} |
| `chromeGpuPssKb` | {'int': 4615} |
| `chromeOtherPssKb` | {'int': 4615} |
| `chromeProcesses` | {'int': 4615} |
| `chromeProfiles` | {'int': 4615} |
| `chromeRendererMaxPssKb` | {'int': 4615} |
| `chromeRendererPssKb` | {'int': 4615} |
| `chromeRenderers` | {'int': 4615} |
| `chromeTabs` | {'int': 4615} |
| `chromeTabsProbedProfiles` | {'int': 4615} |
| `chromeUtilityPssKb` | {'int': 4615} |
| `desktopPssKb` | {'int': 4615} |
| `hostPssKb` | {'int': 4615} |
| `kind` | {'str': 4615} |
| `memAvailableKb` | {'int': 4615} |
| `memTotalKb` | {'int': 4615} |
| `otherPssKb` | {'int': 4615} |
| `processes` | {'int': 4615} |
| `pssFallbackProcesses` | {'int': 4615} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4615} |
| `boundedLogPssKb` | {'int': 4615} |
| `boxNodeOtherPssKb` | {'int': 4615} |
| `cookiePersistPssKb` | {'int': 4615} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4615} |
| `execDaemonWindowProcesses` | {'int': 4615} |
| `execDaemonWindowPssKb` | {'int': 4615} |
| `kind` | {'str': 4615} |
| `playwrightServerPssKb` | {'int': 4615} |
| `playwrightWorkerPssKb` | {'int': 4615} |
| `sandHostPssKb` | {'int': 4615} |
| `sessionSyncPssKb` | {'int': 4615} |
| `supervisorPssKb` | {'int': 4615} |
| `uaGovernorPssKb` | {'int': 4615} |
| `unrecognizedNodeProcesses` | {'int': 4615} |
| `unrecognizedNodePssKb` | {'int': 4615} |
| `webBotAuthPssKb` | {'int': 4615} |
| `windowRouterPssKb` | {'int': 4615} |
| `xfcePanelPssKb` | {'int': 4615} |
| `xvfbPssKb` | {'int': 4615} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1040} |
| `kind` | {'str': 1040} |
| `source` | {'str': 1040} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4615 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
