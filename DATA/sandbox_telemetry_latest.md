# sandbox_telemetry_parse — 2026-12-16 04:56:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3299618 lines=7220
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3217 |
| `process_role_sample` | 3217 |
| `store_fuse_start` | 776 |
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
| `chromeBrowserPssKb` | {'int': 3217} |
| `chromeGpuPssKb` | {'int': 3217} |
| `chromeOtherPssKb` | {'int': 3217} |
| `chromeProcesses` | {'int': 3217} |
| `chromeProfiles` | {'int': 3217} |
| `chromeRendererMaxPssKb` | {'int': 3217} |
| `chromeRendererPssKb` | {'int': 3217} |
| `chromeRenderers` | {'int': 3217} |
| `chromeTabs` | {'int': 3217} |
| `chromeTabsProbedProfiles` | {'int': 3217} |
| `chromeUtilityPssKb` | {'int': 3217} |
| `desktopPssKb` | {'int': 3217} |
| `hostPssKb` | {'int': 3217} |
| `kind` | {'str': 3217} |
| `memAvailableKb` | {'int': 3217} |
| `memTotalKb` | {'int': 3217} |
| `otherPssKb` | {'int': 3217} |
| `processes` | {'int': 3217} |
| `pssFallbackProcesses` | {'int': 3217} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3217} |
| `boundedLogPssKb` | {'int': 3217} |
| `boxNodeOtherPssKb` | {'int': 3217} |
| `cookiePersistPssKb` | {'int': 3217} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3217} |
| `execDaemonWindowProcesses` | {'int': 3217} |
| `execDaemonWindowPssKb` | {'int': 3217} |
| `kind` | {'str': 3217} |
| `playwrightServerPssKb` | {'int': 3217} |
| `playwrightWorkerPssKb` | {'int': 3217} |
| `sandHostPssKb` | {'int': 3217} |
| `sessionSyncPssKb` | {'int': 3217} |
| `supervisorPssKb` | {'int': 3217} |
| `uaGovernorPssKb` | {'int': 3217} |
| `unrecognizedNodeProcesses` | {'int': 3217} |
| `unrecognizedNodePssKb` | {'int': 3217} |
| `webBotAuthPssKb` | {'int': 3217} |
| `windowRouterPssKb` | {'int': 3217} |
| `xfcePanelPssKb` | {'int': 3217} |
| `xvfbPssKb` | {'int': 3217} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 776} |
| `kind` | {'str': 776} |
| `source` | {'str': 776} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3217 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
