# sandbox_telemetry_parse — 2026-12-17 21:40:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5151288 lines=11182
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5021 |
| `process_role_sample` | 5021 |
| `store_fuse_start` | 1130 |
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
| `chromeBrowserPssKb` | {'int': 5021} |
| `chromeGpuPssKb` | {'int': 5021} |
| `chromeOtherPssKb` | {'int': 5021} |
| `chromeProcesses` | {'int': 5021} |
| `chromeProfiles` | {'int': 5021} |
| `chromeRendererMaxPssKb` | {'int': 5021} |
| `chromeRendererPssKb` | {'int': 5021} |
| `chromeRenderers` | {'int': 5021} |
| `chromeTabs` | {'int': 5021} |
| `chromeTabsProbedProfiles` | {'int': 5021} |
| `chromeUtilityPssKb` | {'int': 5021} |
| `desktopPssKb` | {'int': 5021} |
| `hostPssKb` | {'int': 5021} |
| `kind` | {'str': 5021} |
| `memAvailableKb` | {'int': 5021} |
| `memTotalKb` | {'int': 5021} |
| `otherPssKb` | {'int': 5021} |
| `processes` | {'int': 5021} |
| `pssFallbackProcesses` | {'int': 5021} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5021} |
| `boundedLogPssKb` | {'int': 5021} |
| `boxNodeOtherPssKb` | {'int': 5021} |
| `cookiePersistPssKb` | {'int': 5021} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5021} |
| `execDaemonWindowProcesses` | {'int': 5021} |
| `execDaemonWindowPssKb` | {'int': 5021} |
| `kind` | {'str': 5021} |
| `playwrightServerPssKb` | {'int': 5021} |
| `playwrightWorkerPssKb` | {'int': 5021} |
| `sandHostPssKb` | {'int': 5021} |
| `sessionSyncPssKb` | {'int': 5021} |
| `supervisorPssKb` | {'int': 5021} |
| `uaGovernorPssKb` | {'int': 5021} |
| `unrecognizedNodeProcesses` | {'int': 5021} |
| `unrecognizedNodePssKb` | {'int': 5021} |
| `webBotAuthPssKb` | {'int': 5021} |
| `windowRouterPssKb` | {'int': 5021} |
| `xfcePanelPssKb` | {'int': 5021} |
| `xvfbPssKb` | {'int': 5021} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1130} |
| `kind` | {'str': 1130} |
| `source` | {'str': 1130} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5021 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
