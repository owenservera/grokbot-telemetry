# sandbox_telemetry_parse — 2026-12-21 22:56:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6999469 lines=15175
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6830 |
| `process_role_sample` | 6830 |
| `store_fuse_start` | 1503 |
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
| `chromeBrowserPssKb` | {'int': 6830} |
| `chromeGpuPssKb` | {'int': 6830} |
| `chromeOtherPssKb` | {'int': 6830} |
| `chromeProcesses` | {'int': 6830} |
| `chromeProfiles` | {'int': 6830} |
| `chromeRendererMaxPssKb` | {'int': 6830} |
| `chromeRendererPssKb` | {'int': 6830} |
| `chromeRenderers` | {'int': 6830} |
| `chromeTabs` | {'int': 6830} |
| `chromeTabsProbedProfiles` | {'int': 6830} |
| `chromeUtilityPssKb` | {'int': 6830} |
| `desktopPssKb` | {'int': 6830} |
| `hostPssKb` | {'int': 6830} |
| `kind` | {'str': 6830} |
| `memAvailableKb` | {'int': 6830} |
| `memTotalKb` | {'int': 6830} |
| `otherPssKb` | {'int': 6830} |
| `processes` | {'int': 6830} |
| `pssFallbackProcesses` | {'int': 6830} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6830} |
| `boundedLogPssKb` | {'int': 6830} |
| `boxNodeOtherPssKb` | {'int': 6830} |
| `cookiePersistPssKb` | {'int': 6830} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6830} |
| `execDaemonWindowProcesses` | {'int': 6830} |
| `execDaemonWindowPssKb` | {'int': 6830} |
| `kind` | {'str': 6830} |
| `playwrightServerPssKb` | {'int': 6830} |
| `playwrightWorkerPssKb` | {'int': 6830} |
| `sandHostPssKb` | {'int': 6830} |
| `sessionSyncPssKb` | {'int': 6830} |
| `supervisorPssKb` | {'int': 6830} |
| `uaGovernorPssKb` | {'int': 6830} |
| `unrecognizedNodeProcesses` | {'int': 6830} |
| `unrecognizedNodePssKb` | {'int': 6830} |
| `webBotAuthPssKb` | {'int': 6830} |
| `windowRouterPssKb` | {'int': 6830} |
| `xfcePanelPssKb` | {'int': 6830} |
| `xvfbPssKb` | {'int': 6830} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1503} |
| `kind` | {'str': 1503} |
| `source` | {'str': 1503} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6830 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
