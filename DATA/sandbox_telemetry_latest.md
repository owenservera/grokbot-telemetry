# sandbox_telemetry_parse — 2026-12-14 15:48:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1705629 lines=3765
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1666 |
| `process_role_sample` | 1666 |
| `store_fuse_start` | 425 |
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
| `chromeBrowserPssKb` | {'int': 1666} |
| `chromeGpuPssKb` | {'int': 1666} |
| `chromeOtherPssKb` | {'int': 1666} |
| `chromeProcesses` | {'int': 1666} |
| `chromeProfiles` | {'int': 1666} |
| `chromeRendererMaxPssKb` | {'int': 1666} |
| `chromeRendererPssKb` | {'int': 1666} |
| `chromeRenderers` | {'int': 1666} |
| `chromeTabs` | {'int': 1666} |
| `chromeTabsProbedProfiles` | {'int': 1666} |
| `chromeUtilityPssKb` | {'int': 1666} |
| `desktopPssKb` | {'int': 1666} |
| `hostPssKb` | {'int': 1666} |
| `kind` | {'str': 1666} |
| `memAvailableKb` | {'int': 1666} |
| `memTotalKb` | {'int': 1666} |
| `otherPssKb` | {'int': 1666} |
| `processes` | {'int': 1666} |
| `pssFallbackProcesses` | {'int': 1666} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1666} |
| `boundedLogPssKb` | {'int': 1666} |
| `boxNodeOtherPssKb` | {'int': 1666} |
| `cookiePersistPssKb` | {'int': 1666} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1666} |
| `execDaemonWindowProcesses` | {'int': 1666} |
| `execDaemonWindowPssKb` | {'int': 1666} |
| `kind` | {'str': 1666} |
| `playwrightServerPssKb` | {'int': 1666} |
| `playwrightWorkerPssKb` | {'int': 1666} |
| `sandHostPssKb` | {'int': 1666} |
| `sessionSyncPssKb` | {'int': 1666} |
| `supervisorPssKb` | {'int': 1666} |
| `uaGovernorPssKb` | {'int': 1666} |
| `unrecognizedNodeProcesses` | {'int': 1666} |
| `unrecognizedNodePssKb` | {'int': 1666} |
| `webBotAuthPssKb` | {'int': 1666} |
| `windowRouterPssKb` | {'int': 1666} |
| `xfcePanelPssKb` | {'int': 1666} |
| `xvfbPssKb` | {'int': 1666} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 425} |
| `kind` | {'str': 425} |
| `source` | {'str': 425} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1666 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
