# sandbox_telemetry_parse — 2026-12-22 12:23:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7551508 lines=16382
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7368 |
| `process_role_sample` | 7368 |
| `store_fuse_start` | 1634 |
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
| `chromeBrowserPssKb` | {'int': 7368} |
| `chromeGpuPssKb` | {'int': 7368} |
| `chromeOtherPssKb` | {'int': 7368} |
| `chromeProcesses` | {'int': 7368} |
| `chromeProfiles` | {'int': 7368} |
| `chromeRendererMaxPssKb` | {'int': 7368} |
| `chromeRendererPssKb` | {'int': 7368} |
| `chromeRenderers` | {'int': 7368} |
| `chromeTabs` | {'int': 7368} |
| `chromeTabsProbedProfiles` | {'int': 7368} |
| `chromeUtilityPssKb` | {'int': 7368} |
| `desktopPssKb` | {'int': 7368} |
| `hostPssKb` | {'int': 7368} |
| `kind` | {'str': 7368} |
| `memAvailableKb` | {'int': 7368} |
| `memTotalKb` | {'int': 7368} |
| `otherPssKb` | {'int': 7368} |
| `processes` | {'int': 7368} |
| `pssFallbackProcesses` | {'int': 7368} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7368} |
| `boundedLogPssKb` | {'int': 7368} |
| `boxNodeOtherPssKb` | {'int': 7368} |
| `cookiePersistPssKb` | {'int': 7368} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7368} |
| `execDaemonWindowProcesses` | {'int': 7368} |
| `execDaemonWindowPssKb` | {'int': 7368} |
| `kind` | {'str': 7368} |
| `playwrightServerPssKb` | {'int': 7368} |
| `playwrightWorkerPssKb` | {'int': 7368} |
| `sandHostPssKb` | {'int': 7368} |
| `sessionSyncPssKb` | {'int': 7368} |
| `supervisorPssKb` | {'int': 7368} |
| `uaGovernorPssKb` | {'int': 7368} |
| `unrecognizedNodeProcesses` | {'int': 7368} |
| `unrecognizedNodePssKb` | {'int': 7368} |
| `webBotAuthPssKb` | {'int': 7368} |
| `windowRouterPssKb` | {'int': 7368} |
| `xfcePanelPssKb` | {'int': 7368} |
| `xvfbPssKb` | {'int': 7368} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1634} |
| `kind` | {'str': 1634} |
| `source` | {'str': 1634} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7368 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
