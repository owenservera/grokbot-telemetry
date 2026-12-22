# sandbox_telemetry_parse — 2026-12-22 19:06:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7822947 lines=16970
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7632 |
| `process_role_sample` | 7632 |
| `store_fuse_start` | 1694 |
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
| `chromeBrowserPssKb` | {'int': 7632} |
| `chromeGpuPssKb` | {'int': 7632} |
| `chromeOtherPssKb` | {'int': 7632} |
| `chromeProcesses` | {'int': 7632} |
| `chromeProfiles` | {'int': 7632} |
| `chromeRendererMaxPssKb` | {'int': 7632} |
| `chromeRendererPssKb` | {'int': 7632} |
| `chromeRenderers` | {'int': 7632} |
| `chromeTabs` | {'int': 7632} |
| `chromeTabsProbedProfiles` | {'int': 7632} |
| `chromeUtilityPssKb` | {'int': 7632} |
| `desktopPssKb` | {'int': 7632} |
| `hostPssKb` | {'int': 7632} |
| `kind` | {'str': 7632} |
| `memAvailableKb` | {'int': 7632} |
| `memTotalKb` | {'int': 7632} |
| `otherPssKb` | {'int': 7632} |
| `processes` | {'int': 7632} |
| `pssFallbackProcesses` | {'int': 7632} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7632} |
| `boundedLogPssKb` | {'int': 7632} |
| `boxNodeOtherPssKb` | {'int': 7632} |
| `cookiePersistPssKb` | {'int': 7632} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7632} |
| `execDaemonWindowProcesses` | {'int': 7632} |
| `execDaemonWindowPssKb` | {'int': 7632} |
| `kind` | {'str': 7632} |
| `playwrightServerPssKb` | {'int': 7632} |
| `playwrightWorkerPssKb` | {'int': 7632} |
| `sandHostPssKb` | {'int': 7632} |
| `sessionSyncPssKb` | {'int': 7632} |
| `supervisorPssKb` | {'int': 7632} |
| `uaGovernorPssKb` | {'int': 7632} |
| `unrecognizedNodeProcesses` | {'int': 7632} |
| `unrecognizedNodePssKb` | {'int': 7632} |
| `webBotAuthPssKb` | {'int': 7632} |
| `windowRouterPssKb` | {'int': 7632} |
| `xfcePanelPssKb` | {'int': 7632} |
| `xvfbPssKb` | {'int': 7632} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1694} |
| `kind` | {'str': 1694} |
| `source` | {'str': 1694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7632 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
