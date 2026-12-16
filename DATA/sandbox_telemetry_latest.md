# sandbox_telemetry_parse — 2026-12-16 04:47:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3296432 lines=7212
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3214 |
| `process_role_sample` | 3214 |
| `store_fuse_start` | 774 |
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
| `chromeBrowserPssKb` | {'int': 3214} |
| `chromeGpuPssKb` | {'int': 3214} |
| `chromeOtherPssKb` | {'int': 3214} |
| `chromeProcesses` | {'int': 3214} |
| `chromeProfiles` | {'int': 3214} |
| `chromeRendererMaxPssKb` | {'int': 3214} |
| `chromeRendererPssKb` | {'int': 3214} |
| `chromeRenderers` | {'int': 3214} |
| `chromeTabs` | {'int': 3214} |
| `chromeTabsProbedProfiles` | {'int': 3214} |
| `chromeUtilityPssKb` | {'int': 3214} |
| `desktopPssKb` | {'int': 3214} |
| `hostPssKb` | {'int': 3214} |
| `kind` | {'str': 3214} |
| `memAvailableKb` | {'int': 3214} |
| `memTotalKb` | {'int': 3214} |
| `otherPssKb` | {'int': 3214} |
| `processes` | {'int': 3214} |
| `pssFallbackProcesses` | {'int': 3214} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3214} |
| `boundedLogPssKb` | {'int': 3214} |
| `boxNodeOtherPssKb` | {'int': 3214} |
| `cookiePersistPssKb` | {'int': 3214} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3214} |
| `execDaemonWindowProcesses` | {'int': 3214} |
| `execDaemonWindowPssKb` | {'int': 3214} |
| `kind` | {'str': 3214} |
| `playwrightServerPssKb` | {'int': 3214} |
| `playwrightWorkerPssKb` | {'int': 3214} |
| `sandHostPssKb` | {'int': 3214} |
| `sessionSyncPssKb` | {'int': 3214} |
| `supervisorPssKb` | {'int': 3214} |
| `uaGovernorPssKb` | {'int': 3214} |
| `unrecognizedNodeProcesses` | {'int': 3214} |
| `unrecognizedNodePssKb` | {'int': 3214} |
| `webBotAuthPssKb` | {'int': 3214} |
| `windowRouterPssKb` | {'int': 3214} |
| `xfcePanelPssKb` | {'int': 3214} |
| `xvfbPssKb` | {'int': 3214} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 774} |
| `kind` | {'str': 774} |
| `source` | {'str': 774} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3214 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
