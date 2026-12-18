# sandbox_telemetry_parse — 2026-12-18 11:58:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5781746 lines=12537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5639 |
| `process_role_sample` | 5639 |
| `store_fuse_start` | 1249 |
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
| `chromeBrowserPssKb` | {'int': 5639} |
| `chromeGpuPssKb` | {'int': 5639} |
| `chromeOtherPssKb` | {'int': 5639} |
| `chromeProcesses` | {'int': 5639} |
| `chromeProfiles` | {'int': 5639} |
| `chromeRendererMaxPssKb` | {'int': 5639} |
| `chromeRendererPssKb` | {'int': 5639} |
| `chromeRenderers` | {'int': 5639} |
| `chromeTabs` | {'int': 5639} |
| `chromeTabsProbedProfiles` | {'int': 5639} |
| `chromeUtilityPssKb` | {'int': 5639} |
| `desktopPssKb` | {'int': 5639} |
| `hostPssKb` | {'int': 5639} |
| `kind` | {'str': 5639} |
| `memAvailableKb` | {'int': 5639} |
| `memTotalKb` | {'int': 5639} |
| `otherPssKb` | {'int': 5639} |
| `processes` | {'int': 5639} |
| `pssFallbackProcesses` | {'int': 5639} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5639} |
| `boundedLogPssKb` | {'int': 5639} |
| `boxNodeOtherPssKb` | {'int': 5639} |
| `cookiePersistPssKb` | {'int': 5639} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5639} |
| `execDaemonWindowProcesses` | {'int': 5639} |
| `execDaemonWindowPssKb` | {'int': 5639} |
| `kind` | {'str': 5639} |
| `playwrightServerPssKb` | {'int': 5639} |
| `playwrightWorkerPssKb` | {'int': 5639} |
| `sandHostPssKb` | {'int': 5639} |
| `sessionSyncPssKb` | {'int': 5639} |
| `supervisorPssKb` | {'int': 5639} |
| `uaGovernorPssKb` | {'int': 5639} |
| `unrecognizedNodeProcesses` | {'int': 5639} |
| `unrecognizedNodePssKb` | {'int': 5639} |
| `webBotAuthPssKb` | {'int': 5639} |
| `windowRouterPssKb` | {'int': 5639} |
| `xfcePanelPssKb` | {'int': 5639} |
| `xvfbPssKb` | {'int': 5639} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1249} |
| `kind` | {'str': 1249} |
| `source` | {'str': 1249} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5639 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
