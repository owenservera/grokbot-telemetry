# sandbox_telemetry_parse — 2026-12-18 18:23:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6031213 lines=13090
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5882 |
| `process_role_sample` | 5882 |
| `store_fuse_start` | 1316 |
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
| `chromeBrowserPssKb` | {'int': 5882} |
| `chromeGpuPssKb` | {'int': 5882} |
| `chromeOtherPssKb` | {'int': 5882} |
| `chromeProcesses` | {'int': 5882} |
| `chromeProfiles` | {'int': 5882} |
| `chromeRendererMaxPssKb` | {'int': 5882} |
| `chromeRendererPssKb` | {'int': 5882} |
| `chromeRenderers` | {'int': 5882} |
| `chromeTabs` | {'int': 5882} |
| `chromeTabsProbedProfiles` | {'int': 5882} |
| `chromeUtilityPssKb` | {'int': 5882} |
| `desktopPssKb` | {'int': 5882} |
| `hostPssKb` | {'int': 5882} |
| `kind` | {'str': 5882} |
| `memAvailableKb` | {'int': 5882} |
| `memTotalKb` | {'int': 5882} |
| `otherPssKb` | {'int': 5882} |
| `processes` | {'int': 5882} |
| `pssFallbackProcesses` | {'int': 5882} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5882} |
| `boundedLogPssKb` | {'int': 5882} |
| `boxNodeOtherPssKb` | {'int': 5882} |
| `cookiePersistPssKb` | {'int': 5882} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5882} |
| `execDaemonWindowProcesses` | {'int': 5882} |
| `execDaemonWindowPssKb` | {'int': 5882} |
| `kind` | {'str': 5882} |
| `playwrightServerPssKb` | {'int': 5882} |
| `playwrightWorkerPssKb` | {'int': 5882} |
| `sandHostPssKb` | {'int': 5882} |
| `sessionSyncPssKb` | {'int': 5882} |
| `supervisorPssKb` | {'int': 5882} |
| `uaGovernorPssKb` | {'int': 5882} |
| `unrecognizedNodeProcesses` | {'int': 5882} |
| `unrecognizedNodePssKb` | {'int': 5882} |
| `webBotAuthPssKb` | {'int': 5882} |
| `windowRouterPssKb` | {'int': 5882} |
| `xfcePanelPssKb` | {'int': 5882} |
| `xvfbPssKb` | {'int': 5882} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1316} |
| `kind` | {'str': 1316} |
| `source` | {'str': 1316} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5882 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
