# sandbox_telemetry_parse — 2026-12-19 00:15:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6278558 lines=13626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6124 |
| `process_role_sample` | 6124 |
| `store_fuse_start` | 1368 |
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
| `chromeBrowserPssKb` | {'int': 6124} |
| `chromeGpuPssKb` | {'int': 6124} |
| `chromeOtherPssKb` | {'int': 6124} |
| `chromeProcesses` | {'int': 6124} |
| `chromeProfiles` | {'int': 6124} |
| `chromeRendererMaxPssKb` | {'int': 6124} |
| `chromeRendererPssKb` | {'int': 6124} |
| `chromeRenderers` | {'int': 6124} |
| `chromeTabs` | {'int': 6124} |
| `chromeTabsProbedProfiles` | {'int': 6124} |
| `chromeUtilityPssKb` | {'int': 6124} |
| `desktopPssKb` | {'int': 6124} |
| `hostPssKb` | {'int': 6124} |
| `kind` | {'str': 6124} |
| `memAvailableKb` | {'int': 6124} |
| `memTotalKb` | {'int': 6124} |
| `otherPssKb` | {'int': 6124} |
| `processes` | {'int': 6124} |
| `pssFallbackProcesses` | {'int': 6124} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6124} |
| `boundedLogPssKb` | {'int': 6124} |
| `boxNodeOtherPssKb` | {'int': 6124} |
| `cookiePersistPssKb` | {'int': 6124} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6124} |
| `execDaemonWindowProcesses` | {'int': 6124} |
| `execDaemonWindowPssKb` | {'int': 6124} |
| `kind` | {'str': 6124} |
| `playwrightServerPssKb` | {'int': 6124} |
| `playwrightWorkerPssKb` | {'int': 6124} |
| `sandHostPssKb` | {'int': 6124} |
| `sessionSyncPssKb` | {'int': 6124} |
| `supervisorPssKb` | {'int': 6124} |
| `uaGovernorPssKb` | {'int': 6124} |
| `unrecognizedNodeProcesses` | {'int': 6124} |
| `unrecognizedNodePssKb` | {'int': 6124} |
| `webBotAuthPssKb` | {'int': 6124} |
| `windowRouterPssKb` | {'int': 6124} |
| `xfcePanelPssKb` | {'int': 6124} |
| `xvfbPssKb` | {'int': 6124} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1368} |
| `kind` | {'str': 1368} |
| `source` | {'str': 1368} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6124 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
