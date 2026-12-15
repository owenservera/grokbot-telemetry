# sandbox_telemetry_parse — 2026-12-15 16:13:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2746608 lines=6025
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2679 |
| `process_role_sample` | 2679 |
| `store_fuse_start` | 659 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2679} |
| `chromeGpuPssKb` | {'int': 2679} |
| `chromeOtherPssKb` | {'int': 2679} |
| `chromeProcesses` | {'int': 2679} |
| `chromeProfiles` | {'int': 2679} |
| `chromeRendererMaxPssKb` | {'int': 2679} |
| `chromeRendererPssKb` | {'int': 2679} |
| `chromeRenderers` | {'int': 2679} |
| `chromeTabs` | {'int': 2679} |
| `chromeTabsProbedProfiles` | {'int': 2679} |
| `chromeUtilityPssKb` | {'int': 2679} |
| `desktopPssKb` | {'int': 2679} |
| `hostPssKb` | {'int': 2679} |
| `kind` | {'str': 2679} |
| `memAvailableKb` | {'int': 2679} |
| `memTotalKb` | {'int': 2679} |
| `otherPssKb` | {'int': 2679} |
| `processes` | {'int': 2679} |
| `pssFallbackProcesses` | {'int': 2679} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2679} |
| `boundedLogPssKb` | {'int': 2679} |
| `boxNodeOtherPssKb` | {'int': 2679} |
| `cookiePersistPssKb` | {'int': 2679} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2679} |
| `execDaemonWindowProcesses` | {'int': 2679} |
| `execDaemonWindowPssKb` | {'int': 2679} |
| `kind` | {'str': 2679} |
| `playwrightServerPssKb` | {'int': 2679} |
| `playwrightWorkerPssKb` | {'int': 2679} |
| `sandHostPssKb` | {'int': 2679} |
| `sessionSyncPssKb` | {'int': 2679} |
| `supervisorPssKb` | {'int': 2679} |
| `uaGovernorPssKb` | {'int': 2679} |
| `unrecognizedNodeProcesses` | {'int': 2679} |
| `unrecognizedNodePssKb` | {'int': 2679} |
| `webBotAuthPssKb` | {'int': 2679} |
| `windowRouterPssKb` | {'int': 2679} |
| `xfcePanelPssKb` | {'int': 2679} |
| `xvfbPssKb` | {'int': 2679} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 659} |
| `kind` | {'str': 659} |
| `source` | {'str': 659} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2679 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
