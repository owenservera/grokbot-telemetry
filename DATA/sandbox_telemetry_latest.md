# sandbox_telemetry_parse — 2026-12-18 00:40:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5283621 lines=11467
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5151 |
| `process_role_sample` | 5151 |
| `store_fuse_start` | 1155 |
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
| `chromeBrowserPssKb` | {'int': 5151} |
| `chromeGpuPssKb` | {'int': 5151} |
| `chromeOtherPssKb` | {'int': 5151} |
| `chromeProcesses` | {'int': 5151} |
| `chromeProfiles` | {'int': 5151} |
| `chromeRendererMaxPssKb` | {'int': 5151} |
| `chromeRendererPssKb` | {'int': 5151} |
| `chromeRenderers` | {'int': 5151} |
| `chromeTabs` | {'int': 5151} |
| `chromeTabsProbedProfiles` | {'int': 5151} |
| `chromeUtilityPssKb` | {'int': 5151} |
| `desktopPssKb` | {'int': 5151} |
| `hostPssKb` | {'int': 5151} |
| `kind` | {'str': 5151} |
| `memAvailableKb` | {'int': 5151} |
| `memTotalKb` | {'int': 5151} |
| `otherPssKb` | {'int': 5151} |
| `processes` | {'int': 5151} |
| `pssFallbackProcesses` | {'int': 5151} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5151} |
| `boundedLogPssKb` | {'int': 5151} |
| `boxNodeOtherPssKb` | {'int': 5151} |
| `cookiePersistPssKb` | {'int': 5151} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5151} |
| `execDaemonWindowProcesses` | {'int': 5151} |
| `execDaemonWindowPssKb` | {'int': 5151} |
| `kind` | {'str': 5151} |
| `playwrightServerPssKb` | {'int': 5151} |
| `playwrightWorkerPssKb` | {'int': 5151} |
| `sandHostPssKb` | {'int': 5151} |
| `sessionSyncPssKb` | {'int': 5151} |
| `supervisorPssKb` | {'int': 5151} |
| `uaGovernorPssKb` | {'int': 5151} |
| `unrecognizedNodeProcesses` | {'int': 5151} |
| `unrecognizedNodePssKb` | {'int': 5151} |
| `webBotAuthPssKb` | {'int': 5151} |
| `windowRouterPssKb` | {'int': 5151} |
| `xfcePanelPssKb` | {'int': 5151} |
| `xvfbPssKb` | {'int': 5151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1155} |
| `kind` | {'str': 1155} |
| `source` | {'str': 1155} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5151 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
