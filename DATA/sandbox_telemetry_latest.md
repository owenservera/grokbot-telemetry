# sandbox_telemetry_parse — 2026-12-21 15:40:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6678234 lines=14488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6515 |
| `process_role_sample` | 6515 |
| `store_fuse_start` | 1446 |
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
| `chromeBrowserPssKb` | {'int': 6515} |
| `chromeGpuPssKb` | {'int': 6515} |
| `chromeOtherPssKb` | {'int': 6515} |
| `chromeProcesses` | {'int': 6515} |
| `chromeProfiles` | {'int': 6515} |
| `chromeRendererMaxPssKb` | {'int': 6515} |
| `chromeRendererPssKb` | {'int': 6515} |
| `chromeRenderers` | {'int': 6515} |
| `chromeTabs` | {'int': 6515} |
| `chromeTabsProbedProfiles` | {'int': 6515} |
| `chromeUtilityPssKb` | {'int': 6515} |
| `desktopPssKb` | {'int': 6515} |
| `hostPssKb` | {'int': 6515} |
| `kind` | {'str': 6515} |
| `memAvailableKb` | {'int': 6515} |
| `memTotalKb` | {'int': 6515} |
| `otherPssKb` | {'int': 6515} |
| `processes` | {'int': 6515} |
| `pssFallbackProcesses` | {'int': 6515} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6515} |
| `boundedLogPssKb` | {'int': 6515} |
| `boxNodeOtherPssKb` | {'int': 6515} |
| `cookiePersistPssKb` | {'int': 6515} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6515} |
| `execDaemonWindowProcesses` | {'int': 6515} |
| `execDaemonWindowPssKb` | {'int': 6515} |
| `kind` | {'str': 6515} |
| `playwrightServerPssKb` | {'int': 6515} |
| `playwrightWorkerPssKb` | {'int': 6515} |
| `sandHostPssKb` | {'int': 6515} |
| `sessionSyncPssKb` | {'int': 6515} |
| `supervisorPssKb` | {'int': 6515} |
| `uaGovernorPssKb` | {'int': 6515} |
| `unrecognizedNodeProcesses` | {'int': 6515} |
| `unrecognizedNodePssKb` | {'int': 6515} |
| `webBotAuthPssKb` | {'int': 6515} |
| `windowRouterPssKb` | {'int': 6515} |
| `xfcePanelPssKb` | {'int': 6515} |
| `xvfbPssKb` | {'int': 6515} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1446} |
| `kind` | {'str': 1446} |
| `source` | {'str': 1446} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6515 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
