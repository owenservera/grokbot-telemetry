# sandbox_telemetry_parse — 2026-12-18 16:23:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5949981 lines=12909
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5803 |
| `process_role_sample` | 5803 |
| `store_fuse_start` | 1293 |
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
| `chromeBrowserPssKb` | {'int': 5803} |
| `chromeGpuPssKb` | {'int': 5803} |
| `chromeOtherPssKb` | {'int': 5803} |
| `chromeProcesses` | {'int': 5803} |
| `chromeProfiles` | {'int': 5803} |
| `chromeRendererMaxPssKb` | {'int': 5803} |
| `chromeRendererPssKb` | {'int': 5803} |
| `chromeRenderers` | {'int': 5803} |
| `chromeTabs` | {'int': 5803} |
| `chromeTabsProbedProfiles` | {'int': 5803} |
| `chromeUtilityPssKb` | {'int': 5803} |
| `desktopPssKb` | {'int': 5803} |
| `hostPssKb` | {'int': 5803} |
| `kind` | {'str': 5803} |
| `memAvailableKb` | {'int': 5803} |
| `memTotalKb` | {'int': 5803} |
| `otherPssKb` | {'int': 5803} |
| `processes` | {'int': 5803} |
| `pssFallbackProcesses` | {'int': 5803} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5803} |
| `boundedLogPssKb` | {'int': 5803} |
| `boxNodeOtherPssKb` | {'int': 5803} |
| `cookiePersistPssKb` | {'int': 5803} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5803} |
| `execDaemonWindowProcesses` | {'int': 5803} |
| `execDaemonWindowPssKb` | {'int': 5803} |
| `kind` | {'str': 5803} |
| `playwrightServerPssKb` | {'int': 5803} |
| `playwrightWorkerPssKb` | {'int': 5803} |
| `sandHostPssKb` | {'int': 5803} |
| `sessionSyncPssKb` | {'int': 5803} |
| `supervisorPssKb` | {'int': 5803} |
| `uaGovernorPssKb` | {'int': 5803} |
| `unrecognizedNodeProcesses` | {'int': 5803} |
| `unrecognizedNodePssKb` | {'int': 5803} |
| `webBotAuthPssKb` | {'int': 5803} |
| `windowRouterPssKb` | {'int': 5803} |
| `xfcePanelPssKb` | {'int': 5803} |
| `xvfbPssKb` | {'int': 5803} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1293} |
| `kind` | {'str': 1293} |
| `source` | {'str': 1293} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5803 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
