# sandbox_telemetry_parse — 2026-12-16 17:29:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3859300 lines=8412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3763 |
| `process_role_sample` | 3763 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 3763} |
| `chromeGpuPssKb` | {'int': 3763} |
| `chromeOtherPssKb` | {'int': 3763} |
| `chromeProcesses` | {'int': 3763} |
| `chromeProfiles` | {'int': 3763} |
| `chromeRendererMaxPssKb` | {'int': 3763} |
| `chromeRendererPssKb` | {'int': 3763} |
| `chromeRenderers` | {'int': 3763} |
| `chromeTabs` | {'int': 3763} |
| `chromeTabsProbedProfiles` | {'int': 3763} |
| `chromeUtilityPssKb` | {'int': 3763} |
| `desktopPssKb` | {'int': 3763} |
| `hostPssKb` | {'int': 3763} |
| `kind` | {'str': 3763} |
| `memAvailableKb` | {'int': 3763} |
| `memTotalKb` | {'int': 3763} |
| `otherPssKb` | {'int': 3763} |
| `processes` | {'int': 3763} |
| `pssFallbackProcesses` | {'int': 3763} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3763} |
| `boundedLogPssKb` | {'int': 3763} |
| `boxNodeOtherPssKb` | {'int': 3763} |
| `cookiePersistPssKb` | {'int': 3763} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3763} |
| `execDaemonWindowProcesses` | {'int': 3763} |
| `execDaemonWindowPssKb` | {'int': 3763} |
| `kind` | {'str': 3763} |
| `playwrightServerPssKb` | {'int': 3763} |
| `playwrightWorkerPssKb` | {'int': 3763} |
| `sandHostPssKb` | {'int': 3763} |
| `sessionSyncPssKb` | {'int': 3763} |
| `supervisorPssKb` | {'int': 3763} |
| `uaGovernorPssKb` | {'int': 3763} |
| `unrecognizedNodeProcesses` | {'int': 3763} |
| `unrecognizedNodePssKb` | {'int': 3763} |
| `webBotAuthPssKb` | {'int': 3763} |
| `windowRouterPssKb` | {'int': 3763} |
| `xfcePanelPssKb` | {'int': 3763} |
| `xvfbPssKb` | {'int': 3763} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3763 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
