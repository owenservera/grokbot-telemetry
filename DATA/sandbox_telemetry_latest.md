# sandbox_telemetry_parse — 2026-12-21 19:02:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6825229 lines=14803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6659 |
| `process_role_sample` | 6659 |
| `store_fuse_start` | 1473 |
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
| `chromeBrowserPssKb` | {'int': 6659} |
| `chromeGpuPssKb` | {'int': 6659} |
| `chromeOtherPssKb` | {'int': 6659} |
| `chromeProcesses` | {'int': 6659} |
| `chromeProfiles` | {'int': 6659} |
| `chromeRendererMaxPssKb` | {'int': 6659} |
| `chromeRendererPssKb` | {'int': 6659} |
| `chromeRenderers` | {'int': 6659} |
| `chromeTabs` | {'int': 6659} |
| `chromeTabsProbedProfiles` | {'int': 6659} |
| `chromeUtilityPssKb` | {'int': 6659} |
| `desktopPssKb` | {'int': 6659} |
| `hostPssKb` | {'int': 6659} |
| `kind` | {'str': 6659} |
| `memAvailableKb` | {'int': 6659} |
| `memTotalKb` | {'int': 6659} |
| `otherPssKb` | {'int': 6659} |
| `processes` | {'int': 6659} |
| `pssFallbackProcesses` | {'int': 6659} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6659} |
| `boundedLogPssKb` | {'int': 6659} |
| `boxNodeOtherPssKb` | {'int': 6659} |
| `cookiePersistPssKb` | {'int': 6659} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6659} |
| `execDaemonWindowProcesses` | {'int': 6659} |
| `execDaemonWindowPssKb` | {'int': 6659} |
| `kind` | {'str': 6659} |
| `playwrightServerPssKb` | {'int': 6659} |
| `playwrightWorkerPssKb` | {'int': 6659} |
| `sandHostPssKb` | {'int': 6659} |
| `sessionSyncPssKb` | {'int': 6659} |
| `supervisorPssKb` | {'int': 6659} |
| `uaGovernorPssKb` | {'int': 6659} |
| `unrecognizedNodeProcesses` | {'int': 6659} |
| `unrecognizedNodePssKb` | {'int': 6659} |
| `webBotAuthPssKb` | {'int': 6659} |
| `windowRouterPssKb` | {'int': 6659} |
| `xfcePanelPssKb` | {'int': 6659} |
| `xvfbPssKb` | {'int': 6659} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1473} |
| `kind` | {'str': 1473} |
| `source` | {'str': 1473} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6659 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
