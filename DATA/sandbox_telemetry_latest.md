# sandbox_telemetry_parse — 2026-12-23 06:54:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8320054 lines=18040
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8116 |
| `process_role_sample` | 8116 |
| `store_fuse_start` | 1796 |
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
| `chromeBrowserPssKb` | {'int': 8116} |
| `chromeGpuPssKb` | {'int': 8116} |
| `chromeOtherPssKb` | {'int': 8116} |
| `chromeProcesses` | {'int': 8116} |
| `chromeProfiles` | {'int': 8116} |
| `chromeRendererMaxPssKb` | {'int': 8116} |
| `chromeRendererPssKb` | {'int': 8116} |
| `chromeRenderers` | {'int': 8116} |
| `chromeTabs` | {'int': 8116} |
| `chromeTabsProbedProfiles` | {'int': 8116} |
| `chromeUtilityPssKb` | {'int': 8116} |
| `desktopPssKb` | {'int': 8116} |
| `hostPssKb` | {'int': 8116} |
| `kind` | {'str': 8116} |
| `memAvailableKb` | {'int': 8116} |
| `memTotalKb` | {'int': 8116} |
| `otherPssKb` | {'int': 8116} |
| `processes` | {'int': 8116} |
| `pssFallbackProcesses` | {'int': 8116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8116} |
| `boundedLogPssKb` | {'int': 8116} |
| `boxNodeOtherPssKb` | {'int': 8116} |
| `cookiePersistPssKb` | {'int': 8116} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8116} |
| `execDaemonWindowProcesses` | {'int': 8116} |
| `execDaemonWindowPssKb` | {'int': 8116} |
| `kind` | {'str': 8116} |
| `playwrightServerPssKb` | {'int': 8116} |
| `playwrightWorkerPssKb` | {'int': 8116} |
| `sandHostPssKb` | {'int': 8116} |
| `sessionSyncPssKb` | {'int': 8116} |
| `supervisorPssKb` | {'int': 8116} |
| `uaGovernorPssKb` | {'int': 8116} |
| `unrecognizedNodeProcesses` | {'int': 8116} |
| `unrecognizedNodePssKb` | {'int': 8116} |
| `webBotAuthPssKb` | {'int': 8116} |
| `windowRouterPssKb` | {'int': 8116} |
| `xfcePanelPssKb` | {'int': 8116} |
| `xvfbPssKb` | {'int': 8116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1796} |
| `kind` | {'str': 1796} |
| `source` | {'str': 1796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
