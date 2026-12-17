# sandbox_telemetry_parse — 2026-12-17 20:55:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5117489 lines=11112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4989 |
| `process_role_sample` | 4989 |
| `store_fuse_start` | 1124 |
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
| `chromeBrowserPssKb` | {'int': 4989} |
| `chromeGpuPssKb` | {'int': 4989} |
| `chromeOtherPssKb` | {'int': 4989} |
| `chromeProcesses` | {'int': 4989} |
| `chromeProfiles` | {'int': 4989} |
| `chromeRendererMaxPssKb` | {'int': 4989} |
| `chromeRendererPssKb` | {'int': 4989} |
| `chromeRenderers` | {'int': 4989} |
| `chromeTabs` | {'int': 4989} |
| `chromeTabsProbedProfiles` | {'int': 4989} |
| `chromeUtilityPssKb` | {'int': 4989} |
| `desktopPssKb` | {'int': 4989} |
| `hostPssKb` | {'int': 4989} |
| `kind` | {'str': 4989} |
| `memAvailableKb` | {'int': 4989} |
| `memTotalKb` | {'int': 4989} |
| `otherPssKb` | {'int': 4989} |
| `processes` | {'int': 4989} |
| `pssFallbackProcesses` | {'int': 4989} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4989} |
| `boundedLogPssKb` | {'int': 4989} |
| `boxNodeOtherPssKb` | {'int': 4989} |
| `cookiePersistPssKb` | {'int': 4989} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4989} |
| `execDaemonWindowProcesses` | {'int': 4989} |
| `execDaemonWindowPssKb` | {'int': 4989} |
| `kind` | {'str': 4989} |
| `playwrightServerPssKb` | {'int': 4989} |
| `playwrightWorkerPssKb` | {'int': 4989} |
| `sandHostPssKb` | {'int': 4989} |
| `sessionSyncPssKb` | {'int': 4989} |
| `supervisorPssKb` | {'int': 4989} |
| `uaGovernorPssKb` | {'int': 4989} |
| `unrecognizedNodeProcesses` | {'int': 4989} |
| `unrecognizedNodePssKb` | {'int': 4989} |
| `webBotAuthPssKb` | {'int': 4989} |
| `windowRouterPssKb` | {'int': 4989} |
| `xfcePanelPssKb` | {'int': 4989} |
| `xvfbPssKb` | {'int': 4989} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1124} |
| `kind` | {'str': 1124} |
| `source` | {'str': 1124} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4989 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
