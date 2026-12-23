# sandbox_telemetry_parse — 2026-12-23 01:19:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8070373 lines=17513
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7872 |
| `process_role_sample` | 7872 |
| `store_fuse_start` | 1757 |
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
| `chromeBrowserPssKb` | {'int': 7872} |
| `chromeGpuPssKb` | {'int': 7872} |
| `chromeOtherPssKb` | {'int': 7872} |
| `chromeProcesses` | {'int': 7872} |
| `chromeProfiles` | {'int': 7872} |
| `chromeRendererMaxPssKb` | {'int': 7872} |
| `chromeRendererPssKb` | {'int': 7872} |
| `chromeRenderers` | {'int': 7872} |
| `chromeTabs` | {'int': 7872} |
| `chromeTabsProbedProfiles` | {'int': 7872} |
| `chromeUtilityPssKb` | {'int': 7872} |
| `desktopPssKb` | {'int': 7872} |
| `hostPssKb` | {'int': 7872} |
| `kind` | {'str': 7872} |
| `memAvailableKb` | {'int': 7872} |
| `memTotalKb` | {'int': 7872} |
| `otherPssKb` | {'int': 7872} |
| `processes` | {'int': 7872} |
| `pssFallbackProcesses` | {'int': 7872} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7872} |
| `boundedLogPssKb` | {'int': 7872} |
| `boxNodeOtherPssKb` | {'int': 7872} |
| `cookiePersistPssKb` | {'int': 7872} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7872} |
| `execDaemonWindowProcesses` | {'int': 7872} |
| `execDaemonWindowPssKb` | {'int': 7872} |
| `kind` | {'str': 7872} |
| `playwrightServerPssKb` | {'int': 7872} |
| `playwrightWorkerPssKb` | {'int': 7872} |
| `sandHostPssKb` | {'int': 7872} |
| `sessionSyncPssKb` | {'int': 7872} |
| `supervisorPssKb` | {'int': 7872} |
| `uaGovernorPssKb` | {'int': 7872} |
| `unrecognizedNodeProcesses` | {'int': 7872} |
| `unrecognizedNodePssKb` | {'int': 7872} |
| `webBotAuthPssKb` | {'int': 7872} |
| `windowRouterPssKb` | {'int': 7872} |
| `xfcePanelPssKb` | {'int': 7872} |
| `xvfbPssKb` | {'int': 7872} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1757} |
| `kind` | {'str': 1757} |
| `source` | {'str': 1757} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7872 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
