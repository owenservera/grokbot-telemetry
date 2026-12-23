# sandbox_telemetry_parse — 2026-12-23 04:52:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8221137 lines=17835
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8019 |
| `process_role_sample` | 8019 |
| `store_fuse_start` | 1785 |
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
| `chromeBrowserPssKb` | {'int': 8019} |
| `chromeGpuPssKb` | {'int': 8019} |
| `chromeOtherPssKb` | {'int': 8019} |
| `chromeProcesses` | {'int': 8019} |
| `chromeProfiles` | {'int': 8019} |
| `chromeRendererMaxPssKb` | {'int': 8019} |
| `chromeRendererPssKb` | {'int': 8019} |
| `chromeRenderers` | {'int': 8019} |
| `chromeTabs` | {'int': 8019} |
| `chromeTabsProbedProfiles` | {'int': 8019} |
| `chromeUtilityPssKb` | {'int': 8019} |
| `desktopPssKb` | {'int': 8019} |
| `hostPssKb` | {'int': 8019} |
| `kind` | {'str': 8019} |
| `memAvailableKb` | {'int': 8019} |
| `memTotalKb` | {'int': 8019} |
| `otherPssKb` | {'int': 8019} |
| `processes` | {'int': 8019} |
| `pssFallbackProcesses` | {'int': 8019} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8019} |
| `boundedLogPssKb` | {'int': 8019} |
| `boxNodeOtherPssKb` | {'int': 8019} |
| `cookiePersistPssKb` | {'int': 8019} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8019} |
| `execDaemonWindowProcesses` | {'int': 8019} |
| `execDaemonWindowPssKb` | {'int': 8019} |
| `kind` | {'str': 8019} |
| `playwrightServerPssKb` | {'int': 8019} |
| `playwrightWorkerPssKb` | {'int': 8019} |
| `sandHostPssKb` | {'int': 8019} |
| `sessionSyncPssKb` | {'int': 8019} |
| `supervisorPssKb` | {'int': 8019} |
| `uaGovernorPssKb` | {'int': 8019} |
| `unrecognizedNodeProcesses` | {'int': 8019} |
| `unrecognizedNodePssKb` | {'int': 8019} |
| `webBotAuthPssKb` | {'int': 8019} |
| `windowRouterPssKb` | {'int': 8019} |
| `xfcePanelPssKb` | {'int': 8019} |
| `xvfbPssKb` | {'int': 8019} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1785} |
| `kind` | {'str': 1785} |
| `source` | {'str': 1785} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8019 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
