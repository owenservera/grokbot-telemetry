# sandbox_telemetry_parse — 2026-12-18 17:04:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5978737 lines=12973
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5831 |
| `process_role_sample` | 5831 |
| `store_fuse_start` | 1301 |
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
| `chromeBrowserPssKb` | {'int': 5831} |
| `chromeGpuPssKb` | {'int': 5831} |
| `chromeOtherPssKb` | {'int': 5831} |
| `chromeProcesses` | {'int': 5831} |
| `chromeProfiles` | {'int': 5831} |
| `chromeRendererMaxPssKb` | {'int': 5831} |
| `chromeRendererPssKb` | {'int': 5831} |
| `chromeRenderers` | {'int': 5831} |
| `chromeTabs` | {'int': 5831} |
| `chromeTabsProbedProfiles` | {'int': 5831} |
| `chromeUtilityPssKb` | {'int': 5831} |
| `desktopPssKb` | {'int': 5831} |
| `hostPssKb` | {'int': 5831} |
| `kind` | {'str': 5831} |
| `memAvailableKb` | {'int': 5831} |
| `memTotalKb` | {'int': 5831} |
| `otherPssKb` | {'int': 5831} |
| `processes` | {'int': 5831} |
| `pssFallbackProcesses` | {'int': 5831} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5831} |
| `boundedLogPssKb` | {'int': 5831} |
| `boxNodeOtherPssKb` | {'int': 5831} |
| `cookiePersistPssKb` | {'int': 5831} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5831} |
| `execDaemonWindowProcesses` | {'int': 5831} |
| `execDaemonWindowPssKb` | {'int': 5831} |
| `kind` | {'str': 5831} |
| `playwrightServerPssKb` | {'int': 5831} |
| `playwrightWorkerPssKb` | {'int': 5831} |
| `sandHostPssKb` | {'int': 5831} |
| `sessionSyncPssKb` | {'int': 5831} |
| `supervisorPssKb` | {'int': 5831} |
| `uaGovernorPssKb` | {'int': 5831} |
| `unrecognizedNodeProcesses` | {'int': 5831} |
| `unrecognizedNodePssKb` | {'int': 5831} |
| `webBotAuthPssKb` | {'int': 5831} |
| `windowRouterPssKb` | {'int': 5831} |
| `xfcePanelPssKb` | {'int': 5831} |
| `xvfbPssKb` | {'int': 5831} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1301} |
| `kind` | {'str': 1301} |
| `source` | {'str': 1301} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5831 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
