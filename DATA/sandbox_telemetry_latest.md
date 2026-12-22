# sandbox_telemetry_parse — 2026-12-22 04:34:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7237910 lines=15696
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7063 |
| `process_role_sample` | 7063 |
| `store_fuse_start` | 1558 |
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
| `chromeBrowserPssKb` | {'int': 7063} |
| `chromeGpuPssKb` | {'int': 7063} |
| `chromeOtherPssKb` | {'int': 7063} |
| `chromeProcesses` | {'int': 7063} |
| `chromeProfiles` | {'int': 7063} |
| `chromeRendererMaxPssKb` | {'int': 7063} |
| `chromeRendererPssKb` | {'int': 7063} |
| `chromeRenderers` | {'int': 7063} |
| `chromeTabs` | {'int': 7063} |
| `chromeTabsProbedProfiles` | {'int': 7063} |
| `chromeUtilityPssKb` | {'int': 7063} |
| `desktopPssKb` | {'int': 7063} |
| `hostPssKb` | {'int': 7063} |
| `kind` | {'str': 7063} |
| `memAvailableKb` | {'int': 7063} |
| `memTotalKb` | {'int': 7063} |
| `otherPssKb` | {'int': 7063} |
| `processes` | {'int': 7063} |
| `pssFallbackProcesses` | {'int': 7063} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7063} |
| `boundedLogPssKb` | {'int': 7063} |
| `boxNodeOtherPssKb` | {'int': 7063} |
| `cookiePersistPssKb` | {'int': 7063} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7063} |
| `execDaemonWindowProcesses` | {'int': 7063} |
| `execDaemonWindowPssKb` | {'int': 7063} |
| `kind` | {'str': 7063} |
| `playwrightServerPssKb` | {'int': 7063} |
| `playwrightWorkerPssKb` | {'int': 7063} |
| `sandHostPssKb` | {'int': 7063} |
| `sessionSyncPssKb` | {'int': 7063} |
| `supervisorPssKb` | {'int': 7063} |
| `uaGovernorPssKb` | {'int': 7063} |
| `unrecognizedNodeProcesses` | {'int': 7063} |
| `unrecognizedNodePssKb` | {'int': 7063} |
| `webBotAuthPssKb` | {'int': 7063} |
| `windowRouterPssKb` | {'int': 7063} |
| `xfcePanelPssKb` | {'int': 7063} |
| `xvfbPssKb` | {'int': 7063} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1558} |
| `kind` | {'str': 1558} |
| `source` | {'str': 1558} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7063 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
