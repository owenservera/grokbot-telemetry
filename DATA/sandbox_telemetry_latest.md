# sandbox_telemetry_parse — 2026-12-16 11:08:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3565591 lines=7792
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3476 |
| `process_role_sample` | 3476 |
| `store_fuse_start` | 830 |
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
| `chromeBrowserPssKb` | {'int': 3476} |
| `chromeGpuPssKb` | {'int': 3476} |
| `chromeOtherPssKb` | {'int': 3476} |
| `chromeProcesses` | {'int': 3476} |
| `chromeProfiles` | {'int': 3476} |
| `chromeRendererMaxPssKb` | {'int': 3476} |
| `chromeRendererPssKb` | {'int': 3476} |
| `chromeRenderers` | {'int': 3476} |
| `chromeTabs` | {'int': 3476} |
| `chromeTabsProbedProfiles` | {'int': 3476} |
| `chromeUtilityPssKb` | {'int': 3476} |
| `desktopPssKb` | {'int': 3476} |
| `hostPssKb` | {'int': 3476} |
| `kind` | {'str': 3476} |
| `memAvailableKb` | {'int': 3476} |
| `memTotalKb` | {'int': 3476} |
| `otherPssKb` | {'int': 3476} |
| `processes` | {'int': 3476} |
| `pssFallbackProcesses` | {'int': 3476} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3476} |
| `boundedLogPssKb` | {'int': 3476} |
| `boxNodeOtherPssKb` | {'int': 3476} |
| `cookiePersistPssKb` | {'int': 3476} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3476} |
| `execDaemonWindowProcesses` | {'int': 3476} |
| `execDaemonWindowPssKb` | {'int': 3476} |
| `kind` | {'str': 3476} |
| `playwrightServerPssKb` | {'int': 3476} |
| `playwrightWorkerPssKb` | {'int': 3476} |
| `sandHostPssKb` | {'int': 3476} |
| `sessionSyncPssKb` | {'int': 3476} |
| `supervisorPssKb` | {'int': 3476} |
| `uaGovernorPssKb` | {'int': 3476} |
| `unrecognizedNodeProcesses` | {'int': 3476} |
| `unrecognizedNodePssKb` | {'int': 3476} |
| `webBotAuthPssKb` | {'int': 3476} |
| `windowRouterPssKb` | {'int': 3476} |
| `xfcePanelPssKb` | {'int': 3476} |
| `xvfbPssKb` | {'int': 3476} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 830} |
| `kind` | {'str': 830} |
| `source` | {'str': 830} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3476 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
