# sandbox_telemetry_parse — 2026-12-22 00:34:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7067974 lines=15324
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6897 |
| `process_role_sample` | 6897 |
| `store_fuse_start` | 1518 |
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
| `chromeBrowserPssKb` | {'int': 6897} |
| `chromeGpuPssKb` | {'int': 6897} |
| `chromeOtherPssKb` | {'int': 6897} |
| `chromeProcesses` | {'int': 6897} |
| `chromeProfiles` | {'int': 6897} |
| `chromeRendererMaxPssKb` | {'int': 6897} |
| `chromeRendererPssKb` | {'int': 6897} |
| `chromeRenderers` | {'int': 6897} |
| `chromeTabs` | {'int': 6897} |
| `chromeTabsProbedProfiles` | {'int': 6897} |
| `chromeUtilityPssKb` | {'int': 6897} |
| `desktopPssKb` | {'int': 6897} |
| `hostPssKb` | {'int': 6897} |
| `kind` | {'str': 6897} |
| `memAvailableKb` | {'int': 6897} |
| `memTotalKb` | {'int': 6897} |
| `otherPssKb` | {'int': 6897} |
| `processes` | {'int': 6897} |
| `pssFallbackProcesses` | {'int': 6897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6897} |
| `boundedLogPssKb` | {'int': 6897} |
| `boxNodeOtherPssKb` | {'int': 6897} |
| `cookiePersistPssKb` | {'int': 6897} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6897} |
| `execDaemonWindowProcesses` | {'int': 6897} |
| `execDaemonWindowPssKb` | {'int': 6897} |
| `kind` | {'str': 6897} |
| `playwrightServerPssKb` | {'int': 6897} |
| `playwrightWorkerPssKb` | {'int': 6897} |
| `sandHostPssKb` | {'int': 6897} |
| `sessionSyncPssKb` | {'int': 6897} |
| `supervisorPssKb` | {'int': 6897} |
| `uaGovernorPssKb` | {'int': 6897} |
| `unrecognizedNodeProcesses` | {'int': 6897} |
| `unrecognizedNodePssKb` | {'int': 6897} |
| `webBotAuthPssKb` | {'int': 6897} |
| `windowRouterPssKb` | {'int': 6897} |
| `xfcePanelPssKb` | {'int': 6897} |
| `xvfbPssKb` | {'int': 6897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1518} |
| `kind` | {'str': 1518} |
| `source` | {'str': 1518} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
