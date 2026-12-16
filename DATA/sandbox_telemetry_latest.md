# sandbox_telemetry_parse — 2026-12-16 07:02:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3385271 lines=7409
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3300 |
| `process_role_sample` | 3300 |
| `store_fuse_start` | 799 |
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
| `chromeBrowserPssKb` | {'int': 3300} |
| `chromeGpuPssKb` | {'int': 3300} |
| `chromeOtherPssKb` | {'int': 3300} |
| `chromeProcesses` | {'int': 3300} |
| `chromeProfiles` | {'int': 3300} |
| `chromeRendererMaxPssKb` | {'int': 3300} |
| `chromeRendererPssKb` | {'int': 3300} |
| `chromeRenderers` | {'int': 3300} |
| `chromeTabs` | {'int': 3300} |
| `chromeTabsProbedProfiles` | {'int': 3300} |
| `chromeUtilityPssKb` | {'int': 3300} |
| `desktopPssKb` | {'int': 3300} |
| `hostPssKb` | {'int': 3300} |
| `kind` | {'str': 3300} |
| `memAvailableKb` | {'int': 3300} |
| `memTotalKb` | {'int': 3300} |
| `otherPssKb` | {'int': 3300} |
| `processes` | {'int': 3300} |
| `pssFallbackProcesses` | {'int': 3300} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3300} |
| `boundedLogPssKb` | {'int': 3300} |
| `boxNodeOtherPssKb` | {'int': 3300} |
| `cookiePersistPssKb` | {'int': 3300} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3300} |
| `execDaemonWindowProcesses` | {'int': 3300} |
| `execDaemonWindowPssKb` | {'int': 3300} |
| `kind` | {'str': 3300} |
| `playwrightServerPssKb` | {'int': 3300} |
| `playwrightWorkerPssKb` | {'int': 3300} |
| `sandHostPssKb` | {'int': 3300} |
| `sessionSyncPssKb` | {'int': 3300} |
| `supervisorPssKb` | {'int': 3300} |
| `uaGovernorPssKb` | {'int': 3300} |
| `unrecognizedNodeProcesses` | {'int': 3300} |
| `unrecognizedNodePssKb` | {'int': 3300} |
| `webBotAuthPssKb` | {'int': 3300} |
| `windowRouterPssKb` | {'int': 3300} |
| `xfcePanelPssKb` | {'int': 3300} |
| `xvfbPssKb` | {'int': 3300} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 799} |
| `kind` | {'str': 799} |
| `source` | {'str': 799} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3300 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
