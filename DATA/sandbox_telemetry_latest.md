# sandbox_telemetry_parse — 2026-12-15 16:42:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2766354 lines=6070
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2698 |
| `process_role_sample` | 2698 |
| `store_fuse_start` | 664 |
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
| `chromeBrowserPssKb` | {'int': 2698} |
| `chromeGpuPssKb` | {'int': 2698} |
| `chromeOtherPssKb` | {'int': 2698} |
| `chromeProcesses` | {'int': 2698} |
| `chromeProfiles` | {'int': 2698} |
| `chromeRendererMaxPssKb` | {'int': 2698} |
| `chromeRendererPssKb` | {'int': 2698} |
| `chromeRenderers` | {'int': 2698} |
| `chromeTabs` | {'int': 2698} |
| `chromeTabsProbedProfiles` | {'int': 2698} |
| `chromeUtilityPssKb` | {'int': 2698} |
| `desktopPssKb` | {'int': 2698} |
| `hostPssKb` | {'int': 2698} |
| `kind` | {'str': 2698} |
| `memAvailableKb` | {'int': 2698} |
| `memTotalKb` | {'int': 2698} |
| `otherPssKb` | {'int': 2698} |
| `processes` | {'int': 2698} |
| `pssFallbackProcesses` | {'int': 2698} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2698} |
| `boundedLogPssKb` | {'int': 2698} |
| `boxNodeOtherPssKb` | {'int': 2698} |
| `cookiePersistPssKb` | {'int': 2698} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2698} |
| `execDaemonWindowProcesses` | {'int': 2698} |
| `execDaemonWindowPssKb` | {'int': 2698} |
| `kind` | {'str': 2698} |
| `playwrightServerPssKb` | {'int': 2698} |
| `playwrightWorkerPssKb` | {'int': 2698} |
| `sandHostPssKb` | {'int': 2698} |
| `sessionSyncPssKb` | {'int': 2698} |
| `supervisorPssKb` | {'int': 2698} |
| `uaGovernorPssKb` | {'int': 2698} |
| `unrecognizedNodeProcesses` | {'int': 2698} |
| `unrecognizedNodePssKb` | {'int': 2698} |
| `webBotAuthPssKb` | {'int': 2698} |
| `windowRouterPssKb` | {'int': 2698} |
| `xfcePanelPssKb` | {'int': 2698} |
| `xvfbPssKb` | {'int': 2698} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 664} |
| `kind` | {'str': 664} |
| `source` | {'str': 664} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2698 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
