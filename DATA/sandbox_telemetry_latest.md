# sandbox_telemetry_parse — 2026-12-15 15:42:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2725955 lines=5979
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2659 |
| `process_role_sample` | 2659 |
| `store_fuse_start` | 653 |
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
| `chromeBrowserPssKb` | {'int': 2659} |
| `chromeGpuPssKb` | {'int': 2659} |
| `chromeOtherPssKb` | {'int': 2659} |
| `chromeProcesses` | {'int': 2659} |
| `chromeProfiles` | {'int': 2659} |
| `chromeRendererMaxPssKb` | {'int': 2659} |
| `chromeRendererPssKb` | {'int': 2659} |
| `chromeRenderers` | {'int': 2659} |
| `chromeTabs` | {'int': 2659} |
| `chromeTabsProbedProfiles` | {'int': 2659} |
| `chromeUtilityPssKb` | {'int': 2659} |
| `desktopPssKb` | {'int': 2659} |
| `hostPssKb` | {'int': 2659} |
| `kind` | {'str': 2659} |
| `memAvailableKb` | {'int': 2659} |
| `memTotalKb` | {'int': 2659} |
| `otherPssKb` | {'int': 2659} |
| `processes` | {'int': 2659} |
| `pssFallbackProcesses` | {'int': 2659} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2659} |
| `boundedLogPssKb` | {'int': 2659} |
| `boxNodeOtherPssKb` | {'int': 2659} |
| `cookiePersistPssKb` | {'int': 2659} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2659} |
| `execDaemonWindowProcesses` | {'int': 2659} |
| `execDaemonWindowPssKb` | {'int': 2659} |
| `kind` | {'str': 2659} |
| `playwrightServerPssKb` | {'int': 2659} |
| `playwrightWorkerPssKb` | {'int': 2659} |
| `sandHostPssKb` | {'int': 2659} |
| `sessionSyncPssKb` | {'int': 2659} |
| `supervisorPssKb` | {'int': 2659} |
| `uaGovernorPssKb` | {'int': 2659} |
| `unrecognizedNodeProcesses` | {'int': 2659} |
| `unrecognizedNodePssKb` | {'int': 2659} |
| `webBotAuthPssKb` | {'int': 2659} |
| `windowRouterPssKb` | {'int': 2659} |
| `xfcePanelPssKb` | {'int': 2659} |
| `xvfbPssKb` | {'int': 2659} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 653} |
| `kind` | {'str': 653} |
| `source` | {'str': 653} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2659 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
