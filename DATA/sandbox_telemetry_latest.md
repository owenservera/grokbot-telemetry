# sandbox_telemetry_parse — 2026-12-18 03:26:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5400154 lines=11718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5265 |
| `process_role_sample` | 5265 |
| `store_fuse_start` | 1178 |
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
| `chromeBrowserPssKb` | {'int': 5265} |
| `chromeGpuPssKb` | {'int': 5265} |
| `chromeOtherPssKb` | {'int': 5265} |
| `chromeProcesses` | {'int': 5265} |
| `chromeProfiles` | {'int': 5265} |
| `chromeRendererMaxPssKb` | {'int': 5265} |
| `chromeRendererPssKb` | {'int': 5265} |
| `chromeRenderers` | {'int': 5265} |
| `chromeTabs` | {'int': 5265} |
| `chromeTabsProbedProfiles` | {'int': 5265} |
| `chromeUtilityPssKb` | {'int': 5265} |
| `desktopPssKb` | {'int': 5265} |
| `hostPssKb` | {'int': 5265} |
| `kind` | {'str': 5265} |
| `memAvailableKb` | {'int': 5265} |
| `memTotalKb` | {'int': 5265} |
| `otherPssKb` | {'int': 5265} |
| `processes` | {'int': 5265} |
| `pssFallbackProcesses` | {'int': 5265} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5265} |
| `boundedLogPssKb` | {'int': 5265} |
| `boxNodeOtherPssKb` | {'int': 5265} |
| `cookiePersistPssKb` | {'int': 5265} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5265} |
| `execDaemonWindowProcesses` | {'int': 5265} |
| `execDaemonWindowPssKb` | {'int': 5265} |
| `kind` | {'str': 5265} |
| `playwrightServerPssKb` | {'int': 5265} |
| `playwrightWorkerPssKb` | {'int': 5265} |
| `sandHostPssKb` | {'int': 5265} |
| `sessionSyncPssKb` | {'int': 5265} |
| `supervisorPssKb` | {'int': 5265} |
| `uaGovernorPssKb` | {'int': 5265} |
| `unrecognizedNodeProcesses` | {'int': 5265} |
| `unrecognizedNodePssKb` | {'int': 5265} |
| `webBotAuthPssKb` | {'int': 5265} |
| `windowRouterPssKb` | {'int': 5265} |
| `xfcePanelPssKb` | {'int': 5265} |
| `xvfbPssKb` | {'int': 5265} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1178} |
| `kind` | {'str': 1178} |
| `source` | {'str': 1178} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5265 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
