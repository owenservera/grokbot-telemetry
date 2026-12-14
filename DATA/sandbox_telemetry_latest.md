# sandbox_telemetry_parse — 2026-12-14 21:28:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1937190 lines=4271
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1891 |
| `process_role_sample` | 1891 |
| `store_fuse_start` | 481 |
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
| `chromeBrowserPssKb` | {'int': 1891} |
| `chromeGpuPssKb` | {'int': 1891} |
| `chromeOtherPssKb` | {'int': 1891} |
| `chromeProcesses` | {'int': 1891} |
| `chromeProfiles` | {'int': 1891} |
| `chromeRendererMaxPssKb` | {'int': 1891} |
| `chromeRendererPssKb` | {'int': 1891} |
| `chromeRenderers` | {'int': 1891} |
| `chromeTabs` | {'int': 1891} |
| `chromeTabsProbedProfiles` | {'int': 1891} |
| `chromeUtilityPssKb` | {'int': 1891} |
| `desktopPssKb` | {'int': 1891} |
| `hostPssKb` | {'int': 1891} |
| `kind` | {'str': 1891} |
| `memAvailableKb` | {'int': 1891} |
| `memTotalKb` | {'int': 1891} |
| `otherPssKb` | {'int': 1891} |
| `processes` | {'int': 1891} |
| `pssFallbackProcesses` | {'int': 1891} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1891} |
| `boundedLogPssKb` | {'int': 1891} |
| `boxNodeOtherPssKb` | {'int': 1891} |
| `cookiePersistPssKb` | {'int': 1891} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1891} |
| `execDaemonWindowProcesses` | {'int': 1891} |
| `execDaemonWindowPssKb` | {'int': 1891} |
| `kind` | {'str': 1891} |
| `playwrightServerPssKb` | {'int': 1891} |
| `playwrightWorkerPssKb` | {'int': 1891} |
| `sandHostPssKb` | {'int': 1891} |
| `sessionSyncPssKb` | {'int': 1891} |
| `supervisorPssKb` | {'int': 1891} |
| `uaGovernorPssKb` | {'int': 1891} |
| `unrecognizedNodeProcesses` | {'int': 1891} |
| `unrecognizedNodePssKb` | {'int': 1891} |
| `webBotAuthPssKb` | {'int': 1891} |
| `windowRouterPssKb` | {'int': 1891} |
| `xfcePanelPssKb` | {'int': 1891} |
| `xvfbPssKb` | {'int': 1891} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 481} |
| `kind` | {'str': 481} |
| `source` | {'str': 481} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1891 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
