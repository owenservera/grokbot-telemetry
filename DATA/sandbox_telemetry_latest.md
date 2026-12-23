# sandbox_telemetry_parse — 2026-12-23 06:59:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8325113 lines=18050
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8121 |
| `process_role_sample` | 8121 |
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
| `chromeBrowserPssKb` | {'int': 8121} |
| `chromeGpuPssKb` | {'int': 8121} |
| `chromeOtherPssKb` | {'int': 8121} |
| `chromeProcesses` | {'int': 8121} |
| `chromeProfiles` | {'int': 8121} |
| `chromeRendererMaxPssKb` | {'int': 8121} |
| `chromeRendererPssKb` | {'int': 8121} |
| `chromeRenderers` | {'int': 8121} |
| `chromeTabs` | {'int': 8121} |
| `chromeTabsProbedProfiles` | {'int': 8121} |
| `chromeUtilityPssKb` | {'int': 8121} |
| `desktopPssKb` | {'int': 8121} |
| `hostPssKb` | {'int': 8121} |
| `kind` | {'str': 8121} |
| `memAvailableKb` | {'int': 8121} |
| `memTotalKb` | {'int': 8121} |
| `otherPssKb` | {'int': 8121} |
| `processes` | {'int': 8121} |
| `pssFallbackProcesses` | {'int': 8121} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8121} |
| `boundedLogPssKb` | {'int': 8121} |
| `boxNodeOtherPssKb` | {'int': 8121} |
| `cookiePersistPssKb` | {'int': 8121} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8121} |
| `execDaemonWindowProcesses` | {'int': 8121} |
| `execDaemonWindowPssKb` | {'int': 8121} |
| `kind` | {'str': 8121} |
| `playwrightServerPssKb` | {'int': 8121} |
| `playwrightWorkerPssKb` | {'int': 8121} |
| `sandHostPssKb` | {'int': 8121} |
| `sessionSyncPssKb` | {'int': 8121} |
| `supervisorPssKb` | {'int': 8121} |
| `uaGovernorPssKb` | {'int': 8121} |
| `unrecognizedNodeProcesses` | {'int': 8121} |
| `unrecognizedNodePssKb` | {'int': 8121} |
| `webBotAuthPssKb` | {'int': 8121} |
| `windowRouterPssKb` | {'int': 8121} |
| `xfcePanelPssKb` | {'int': 8121} |
| `xvfbPssKb` | {'int': 8121} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1796} |
| `kind` | {'str': 1796} |
| `source` | {'str': 1796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8121 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
