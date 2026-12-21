# sandbox_telemetry_parse — 2026-12-21 20:00:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6866058 lines=14891
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6699 |
| `process_role_sample` | 6699 |
| `store_fuse_start` | 1481 |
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
| `chromeBrowserPssKb` | {'int': 6699} |
| `chromeGpuPssKb` | {'int': 6699} |
| `chromeOtherPssKb` | {'int': 6699} |
| `chromeProcesses` | {'int': 6699} |
| `chromeProfiles` | {'int': 6699} |
| `chromeRendererMaxPssKb` | {'int': 6699} |
| `chromeRendererPssKb` | {'int': 6699} |
| `chromeRenderers` | {'int': 6699} |
| `chromeTabs` | {'int': 6699} |
| `chromeTabsProbedProfiles` | {'int': 6699} |
| `chromeUtilityPssKb` | {'int': 6699} |
| `desktopPssKb` | {'int': 6699} |
| `hostPssKb` | {'int': 6699} |
| `kind` | {'str': 6699} |
| `memAvailableKb` | {'int': 6699} |
| `memTotalKb` | {'int': 6699} |
| `otherPssKb` | {'int': 6699} |
| `processes` | {'int': 6699} |
| `pssFallbackProcesses` | {'int': 6699} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6699} |
| `boundedLogPssKb` | {'int': 6699} |
| `boxNodeOtherPssKb` | {'int': 6699} |
| `cookiePersistPssKb` | {'int': 6699} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6699} |
| `execDaemonWindowProcesses` | {'int': 6699} |
| `execDaemonWindowPssKb` | {'int': 6699} |
| `kind` | {'str': 6699} |
| `playwrightServerPssKb` | {'int': 6699} |
| `playwrightWorkerPssKb` | {'int': 6699} |
| `sandHostPssKb` | {'int': 6699} |
| `sessionSyncPssKb` | {'int': 6699} |
| `supervisorPssKb` | {'int': 6699} |
| `uaGovernorPssKb` | {'int': 6699} |
| `unrecognizedNodeProcesses` | {'int': 6699} |
| `unrecognizedNodePssKb` | {'int': 6699} |
| `webBotAuthPssKb` | {'int': 6699} |
| `windowRouterPssKb` | {'int': 6699} |
| `xfcePanelPssKb` | {'int': 6699} |
| `xvfbPssKb` | {'int': 6699} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1481} |
| `kind` | {'str': 1481} |
| `source` | {'str': 1481} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6699 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
