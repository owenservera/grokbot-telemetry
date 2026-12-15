# sandbox_telemetry_parse — 2026-12-15 09:06:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2438141 lines=5353
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2379 |
| `process_role_sample` | 2379 |
| `store_fuse_start` | 587 |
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
| `chromeBrowserPssKb` | {'int': 2379} |
| `chromeGpuPssKb` | {'int': 2379} |
| `chromeOtherPssKb` | {'int': 2379} |
| `chromeProcesses` | {'int': 2379} |
| `chromeProfiles` | {'int': 2379} |
| `chromeRendererMaxPssKb` | {'int': 2379} |
| `chromeRendererPssKb` | {'int': 2379} |
| `chromeRenderers` | {'int': 2379} |
| `chromeTabs` | {'int': 2379} |
| `chromeTabsProbedProfiles` | {'int': 2379} |
| `chromeUtilityPssKb` | {'int': 2379} |
| `desktopPssKb` | {'int': 2379} |
| `hostPssKb` | {'int': 2379} |
| `kind` | {'str': 2379} |
| `memAvailableKb` | {'int': 2379} |
| `memTotalKb` | {'int': 2379} |
| `otherPssKb` | {'int': 2379} |
| `processes` | {'int': 2379} |
| `pssFallbackProcesses` | {'int': 2379} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2379} |
| `boundedLogPssKb` | {'int': 2379} |
| `boxNodeOtherPssKb` | {'int': 2379} |
| `cookiePersistPssKb` | {'int': 2379} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2379} |
| `execDaemonWindowProcesses` | {'int': 2379} |
| `execDaemonWindowPssKb` | {'int': 2379} |
| `kind` | {'str': 2379} |
| `playwrightServerPssKb` | {'int': 2379} |
| `playwrightWorkerPssKb` | {'int': 2379} |
| `sandHostPssKb` | {'int': 2379} |
| `sessionSyncPssKb` | {'int': 2379} |
| `supervisorPssKb` | {'int': 2379} |
| `uaGovernorPssKb` | {'int': 2379} |
| `unrecognizedNodeProcesses` | {'int': 2379} |
| `unrecognizedNodePssKb` | {'int': 2379} |
| `webBotAuthPssKb` | {'int': 2379} |
| `windowRouterPssKb` | {'int': 2379} |
| `xfcePanelPssKb` | {'int': 2379} |
| `xvfbPssKb` | {'int': 2379} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2379 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
