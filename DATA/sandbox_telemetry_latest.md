# sandbox_telemetry_parse — 2026-12-15 15:48:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2730073 lines=5988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2663 |
| `process_role_sample` | 2663 |
| `store_fuse_start` | 654 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2663} |
| `chromeGpuPssKb` | {'int': 2663} |
| `chromeOtherPssKb` | {'int': 2663} |
| `chromeProcesses` | {'int': 2663} |
| `chromeProfiles` | {'int': 2663} |
| `chromeRendererMaxPssKb` | {'int': 2663} |
| `chromeRendererPssKb` | {'int': 2663} |
| `chromeRenderers` | {'int': 2663} |
| `chromeTabs` | {'int': 2663} |
| `chromeTabsProbedProfiles` | {'int': 2663} |
| `chromeUtilityPssKb` | {'int': 2663} |
| `desktopPssKb` | {'int': 2663} |
| `hostPssKb` | {'int': 2663} |
| `kind` | {'str': 2663} |
| `memAvailableKb` | {'int': 2663} |
| `memTotalKb` | {'int': 2663} |
| `otherPssKb` | {'int': 2663} |
| `processes` | {'int': 2663} |
| `pssFallbackProcesses` | {'int': 2663} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2663} |
| `boundedLogPssKb` | {'int': 2663} |
| `boxNodeOtherPssKb` | {'int': 2663} |
| `cookiePersistPssKb` | {'int': 2663} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2663} |
| `execDaemonWindowProcesses` | {'int': 2663} |
| `execDaemonWindowPssKb` | {'int': 2663} |
| `kind` | {'str': 2663} |
| `playwrightServerPssKb` | {'int': 2663} |
| `playwrightWorkerPssKb` | {'int': 2663} |
| `sandHostPssKb` | {'int': 2663} |
| `sessionSyncPssKb` | {'int': 2663} |
| `supervisorPssKb` | {'int': 2663} |
| `uaGovernorPssKb` | {'int': 2663} |
| `unrecognizedNodeProcesses` | {'int': 2663} |
| `unrecognizedNodePssKb` | {'int': 2663} |
| `webBotAuthPssKb` | {'int': 2663} |
| `windowRouterPssKb` | {'int': 2663} |
| `xfcePanelPssKb` | {'int': 2663} |
| `xvfbPssKb` | {'int': 2663} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 654} |
| `kind` | {'str': 654} |
| `source` | {'str': 654} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2663 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
