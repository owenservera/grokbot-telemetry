# sandbox_telemetry_parse — 2026-12-18 01:49:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5333579 lines=11572
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5200 |
| `process_role_sample` | 5200 |
| `store_fuse_start` | 1162 |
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
| `chromeBrowserPssKb` | {'int': 5200} |
| `chromeGpuPssKb` | {'int': 5200} |
| `chromeOtherPssKb` | {'int': 5200} |
| `chromeProcesses` | {'int': 5200} |
| `chromeProfiles` | {'int': 5200} |
| `chromeRendererMaxPssKb` | {'int': 5200} |
| `chromeRendererPssKb` | {'int': 5200} |
| `chromeRenderers` | {'int': 5200} |
| `chromeTabs` | {'int': 5200} |
| `chromeTabsProbedProfiles` | {'int': 5200} |
| `chromeUtilityPssKb` | {'int': 5200} |
| `desktopPssKb` | {'int': 5200} |
| `hostPssKb` | {'int': 5200} |
| `kind` | {'str': 5200} |
| `memAvailableKb` | {'int': 5200} |
| `memTotalKb` | {'int': 5200} |
| `otherPssKb` | {'int': 5200} |
| `processes` | {'int': 5200} |
| `pssFallbackProcesses` | {'int': 5200} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5200} |
| `boundedLogPssKb` | {'int': 5200} |
| `boxNodeOtherPssKb` | {'int': 5200} |
| `cookiePersistPssKb` | {'int': 5200} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5200} |
| `execDaemonWindowProcesses` | {'int': 5200} |
| `execDaemonWindowPssKb` | {'int': 5200} |
| `kind` | {'str': 5200} |
| `playwrightServerPssKb` | {'int': 5200} |
| `playwrightWorkerPssKb` | {'int': 5200} |
| `sandHostPssKb` | {'int': 5200} |
| `sessionSyncPssKb` | {'int': 5200} |
| `supervisorPssKb` | {'int': 5200} |
| `uaGovernorPssKb` | {'int': 5200} |
| `unrecognizedNodeProcesses` | {'int': 5200} |
| `unrecognizedNodePssKb` | {'int': 5200} |
| `webBotAuthPssKb` | {'int': 5200} |
| `windowRouterPssKb` | {'int': 5200} |
| `xfcePanelPssKb` | {'int': 5200} |
| `xvfbPssKb` | {'int': 5200} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1162} |
| `kind` | {'str': 1162} |
| `source` | {'str': 1162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5200 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
