# sandbox_telemetry_parse — 2026-12-18 18:26:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6034321 lines=13097
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5885 |
| `process_role_sample` | 5885 |
| `store_fuse_start` | 1317 |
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
| `chromeBrowserPssKb` | {'int': 5885} |
| `chromeGpuPssKb` | {'int': 5885} |
| `chromeOtherPssKb` | {'int': 5885} |
| `chromeProcesses` | {'int': 5885} |
| `chromeProfiles` | {'int': 5885} |
| `chromeRendererMaxPssKb` | {'int': 5885} |
| `chromeRendererPssKb` | {'int': 5885} |
| `chromeRenderers` | {'int': 5885} |
| `chromeTabs` | {'int': 5885} |
| `chromeTabsProbedProfiles` | {'int': 5885} |
| `chromeUtilityPssKb` | {'int': 5885} |
| `desktopPssKb` | {'int': 5885} |
| `hostPssKb` | {'int': 5885} |
| `kind` | {'str': 5885} |
| `memAvailableKb` | {'int': 5885} |
| `memTotalKb` | {'int': 5885} |
| `otherPssKb` | {'int': 5885} |
| `processes` | {'int': 5885} |
| `pssFallbackProcesses` | {'int': 5885} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5885} |
| `boundedLogPssKb` | {'int': 5885} |
| `boxNodeOtherPssKb` | {'int': 5885} |
| `cookiePersistPssKb` | {'int': 5885} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5885} |
| `execDaemonWindowProcesses` | {'int': 5885} |
| `execDaemonWindowPssKb` | {'int': 5885} |
| `kind` | {'str': 5885} |
| `playwrightServerPssKb` | {'int': 5885} |
| `playwrightWorkerPssKb` | {'int': 5885} |
| `sandHostPssKb` | {'int': 5885} |
| `sessionSyncPssKb` | {'int': 5885} |
| `supervisorPssKb` | {'int': 5885} |
| `uaGovernorPssKb` | {'int': 5885} |
| `unrecognizedNodeProcesses` | {'int': 5885} |
| `unrecognizedNodePssKb` | {'int': 5885} |
| `webBotAuthPssKb` | {'int': 5885} |
| `windowRouterPssKb` | {'int': 5885} |
| `xfcePanelPssKb` | {'int': 5885} |
| `xvfbPssKb` | {'int': 5885} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1317} |
| `kind` | {'str': 1317} |
| `source` | {'str': 1317} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5885 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
