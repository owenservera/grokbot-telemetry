# sandbox_telemetry_parse — 2026-12-23 00:45:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8050720 lines=17469
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7853 |
| `process_role_sample` | 7853 |
| `store_fuse_start` | 1751 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7853} |
| `chromeGpuPssKb` | {'int': 7853} |
| `chromeOtherPssKb` | {'int': 7853} |
| `chromeProcesses` | {'int': 7853} |
| `chromeProfiles` | {'int': 7853} |
| `chromeRendererMaxPssKb` | {'int': 7853} |
| `chromeRendererPssKb` | {'int': 7853} |
| `chromeRenderers` | {'int': 7853} |
| `chromeTabs` | {'int': 7853} |
| `chromeTabsProbedProfiles` | {'int': 7853} |
| `chromeUtilityPssKb` | {'int': 7853} |
| `desktopPssKb` | {'int': 7853} |
| `hostPssKb` | {'int': 7853} |
| `kind` | {'str': 7853} |
| `memAvailableKb` | {'int': 7853} |
| `memTotalKb` | {'int': 7853} |
| `otherPssKb` | {'int': 7853} |
| `processes` | {'int': 7853} |
| `pssFallbackProcesses` | {'int': 7853} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7853} |
| `boundedLogPssKb` | {'int': 7853} |
| `boxNodeOtherPssKb` | {'int': 7853} |
| `cookiePersistPssKb` | {'int': 7853} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7853} |
| `execDaemonWindowProcesses` | {'int': 7853} |
| `execDaemonWindowPssKb` | {'int': 7853} |
| `kind` | {'str': 7853} |
| `playwrightServerPssKb` | {'int': 7853} |
| `playwrightWorkerPssKb` | {'int': 7853} |
| `sandHostPssKb` | {'int': 7853} |
| `sessionSyncPssKb` | {'int': 7853} |
| `supervisorPssKb` | {'int': 7853} |
| `uaGovernorPssKb` | {'int': 7853} |
| `unrecognizedNodeProcesses` | {'int': 7853} |
| `unrecognizedNodePssKb` | {'int': 7853} |
| `webBotAuthPssKb` | {'int': 7853} |
| `windowRouterPssKb` | {'int': 7853} |
| `xfcePanelPssKb` | {'int': 7853} |
| `xvfbPssKb` | {'int': 7853} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1751} |
| `kind` | {'str': 1751} |
| `source` | {'str': 1751} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7853 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
