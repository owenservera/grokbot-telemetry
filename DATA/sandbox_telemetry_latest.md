# sandbox_telemetry_parse — 2026-12-15 17:00:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2777774 lines=6096
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2709 |
| `process_role_sample` | 2709 |
| `store_fuse_start` | 668 |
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
| `chromeBrowserPssKb` | {'int': 2709} |
| `chromeGpuPssKb` | {'int': 2709} |
| `chromeOtherPssKb` | {'int': 2709} |
| `chromeProcesses` | {'int': 2709} |
| `chromeProfiles` | {'int': 2709} |
| `chromeRendererMaxPssKb` | {'int': 2709} |
| `chromeRendererPssKb` | {'int': 2709} |
| `chromeRenderers` | {'int': 2709} |
| `chromeTabs` | {'int': 2709} |
| `chromeTabsProbedProfiles` | {'int': 2709} |
| `chromeUtilityPssKb` | {'int': 2709} |
| `desktopPssKb` | {'int': 2709} |
| `hostPssKb` | {'int': 2709} |
| `kind` | {'str': 2709} |
| `memAvailableKb` | {'int': 2709} |
| `memTotalKb` | {'int': 2709} |
| `otherPssKb` | {'int': 2709} |
| `processes` | {'int': 2709} |
| `pssFallbackProcesses` | {'int': 2709} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2709} |
| `boundedLogPssKb` | {'int': 2709} |
| `boxNodeOtherPssKb` | {'int': 2709} |
| `cookiePersistPssKb` | {'int': 2709} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2709} |
| `execDaemonWindowProcesses` | {'int': 2709} |
| `execDaemonWindowPssKb` | {'int': 2709} |
| `kind` | {'str': 2709} |
| `playwrightServerPssKb` | {'int': 2709} |
| `playwrightWorkerPssKb` | {'int': 2709} |
| `sandHostPssKb` | {'int': 2709} |
| `sessionSyncPssKb` | {'int': 2709} |
| `supervisorPssKb` | {'int': 2709} |
| `uaGovernorPssKb` | {'int': 2709} |
| `unrecognizedNodeProcesses` | {'int': 2709} |
| `unrecognizedNodePssKb` | {'int': 2709} |
| `webBotAuthPssKb` | {'int': 2709} |
| `windowRouterPssKb` | {'int': 2709} |
| `xfcePanelPssKb` | {'int': 2709} |
| `xvfbPssKb` | {'int': 2709} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 668} |
| `kind` | {'str': 668} |
| `source` | {'str': 668} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2709 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
