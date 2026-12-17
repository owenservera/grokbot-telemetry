# sandbox_telemetry_parse — 2026-12-17 11:18:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4680834 lines=10168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4564 |
| `process_role_sample` | 4564 |
| `store_fuse_start` | 1030 |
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
| `chromeBrowserPssKb` | {'int': 4564} |
| `chromeGpuPssKb` | {'int': 4564} |
| `chromeOtherPssKb` | {'int': 4564} |
| `chromeProcesses` | {'int': 4564} |
| `chromeProfiles` | {'int': 4564} |
| `chromeRendererMaxPssKb` | {'int': 4564} |
| `chromeRendererPssKb` | {'int': 4564} |
| `chromeRenderers` | {'int': 4564} |
| `chromeTabs` | {'int': 4564} |
| `chromeTabsProbedProfiles` | {'int': 4564} |
| `chromeUtilityPssKb` | {'int': 4564} |
| `desktopPssKb` | {'int': 4564} |
| `hostPssKb` | {'int': 4564} |
| `kind` | {'str': 4564} |
| `memAvailableKb` | {'int': 4564} |
| `memTotalKb` | {'int': 4564} |
| `otherPssKb` | {'int': 4564} |
| `processes` | {'int': 4564} |
| `pssFallbackProcesses` | {'int': 4564} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4564} |
| `boundedLogPssKb` | {'int': 4564} |
| `boxNodeOtherPssKb` | {'int': 4564} |
| `cookiePersistPssKb` | {'int': 4564} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4564} |
| `execDaemonWindowProcesses` | {'int': 4564} |
| `execDaemonWindowPssKb` | {'int': 4564} |
| `kind` | {'str': 4564} |
| `playwrightServerPssKb` | {'int': 4564} |
| `playwrightWorkerPssKb` | {'int': 4564} |
| `sandHostPssKb` | {'int': 4564} |
| `sessionSyncPssKb` | {'int': 4564} |
| `supervisorPssKb` | {'int': 4564} |
| `uaGovernorPssKb` | {'int': 4564} |
| `unrecognizedNodeProcesses` | {'int': 4564} |
| `unrecognizedNodePssKb` | {'int': 4564} |
| `webBotAuthPssKb` | {'int': 4564} |
| `windowRouterPssKb` | {'int': 4564} |
| `xfcePanelPssKb` | {'int': 4564} |
| `xvfbPssKb` | {'int': 4564} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1030} |
| `kind` | {'str': 1030} |
| `source` | {'str': 1030} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4564 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
