# sandbox_telemetry_parse — 2026-12-16 20:48:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4006951 lines=8727
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3907 |
| `process_role_sample` | 3907 |
| `store_fuse_start` | 903 |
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
| `chromeBrowserPssKb` | {'int': 3907} |
| `chromeGpuPssKb` | {'int': 3907} |
| `chromeOtherPssKb` | {'int': 3907} |
| `chromeProcesses` | {'int': 3907} |
| `chromeProfiles` | {'int': 3907} |
| `chromeRendererMaxPssKb` | {'int': 3907} |
| `chromeRendererPssKb` | {'int': 3907} |
| `chromeRenderers` | {'int': 3907} |
| `chromeTabs` | {'int': 3907} |
| `chromeTabsProbedProfiles` | {'int': 3907} |
| `chromeUtilityPssKb` | {'int': 3907} |
| `desktopPssKb` | {'int': 3907} |
| `hostPssKb` | {'int': 3907} |
| `kind` | {'str': 3907} |
| `memAvailableKb` | {'int': 3907} |
| `memTotalKb` | {'int': 3907} |
| `otherPssKb` | {'int': 3907} |
| `processes` | {'int': 3907} |
| `pssFallbackProcesses` | {'int': 3907} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3907} |
| `boundedLogPssKb` | {'int': 3907} |
| `boxNodeOtherPssKb` | {'int': 3907} |
| `cookiePersistPssKb` | {'int': 3907} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3907} |
| `execDaemonWindowProcesses` | {'int': 3907} |
| `execDaemonWindowPssKb` | {'int': 3907} |
| `kind` | {'str': 3907} |
| `playwrightServerPssKb` | {'int': 3907} |
| `playwrightWorkerPssKb` | {'int': 3907} |
| `sandHostPssKb` | {'int': 3907} |
| `sessionSyncPssKb` | {'int': 3907} |
| `supervisorPssKb` | {'int': 3907} |
| `uaGovernorPssKb` | {'int': 3907} |
| `unrecognizedNodeProcesses` | {'int': 3907} |
| `unrecognizedNodePssKb` | {'int': 3907} |
| `webBotAuthPssKb` | {'int': 3907} |
| `windowRouterPssKb` | {'int': 3907} |
| `xfcePanelPssKb` | {'int': 3907} |
| `xvfbPssKb` | {'int': 3907} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 903} |
| `kind` | {'str': 903} |
| `source` | {'str': 903} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3907 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
