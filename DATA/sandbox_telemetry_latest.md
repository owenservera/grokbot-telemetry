# sandbox_telemetry_parse — 2026-12-16 12:43:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3629362 lines=7930
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3538 |
| `process_role_sample` | 3538 |
| `store_fuse_start` | 844 |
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
| `chromeBrowserPssKb` | {'int': 3538} |
| `chromeGpuPssKb` | {'int': 3538} |
| `chromeOtherPssKb` | {'int': 3538} |
| `chromeProcesses` | {'int': 3538} |
| `chromeProfiles` | {'int': 3538} |
| `chromeRendererMaxPssKb` | {'int': 3538} |
| `chromeRendererPssKb` | {'int': 3538} |
| `chromeRenderers` | {'int': 3538} |
| `chromeTabs` | {'int': 3538} |
| `chromeTabsProbedProfiles` | {'int': 3538} |
| `chromeUtilityPssKb` | {'int': 3538} |
| `desktopPssKb` | {'int': 3538} |
| `hostPssKb` | {'int': 3538} |
| `kind` | {'str': 3538} |
| `memAvailableKb` | {'int': 3538} |
| `memTotalKb` | {'int': 3538} |
| `otherPssKb` | {'int': 3538} |
| `processes` | {'int': 3538} |
| `pssFallbackProcesses` | {'int': 3538} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3538} |
| `boundedLogPssKb` | {'int': 3538} |
| `boxNodeOtherPssKb` | {'int': 3538} |
| `cookiePersistPssKb` | {'int': 3538} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3538} |
| `execDaemonWindowProcesses` | {'int': 3538} |
| `execDaemonWindowPssKb` | {'int': 3538} |
| `kind` | {'str': 3538} |
| `playwrightServerPssKb` | {'int': 3538} |
| `playwrightWorkerPssKb` | {'int': 3538} |
| `sandHostPssKb` | {'int': 3538} |
| `sessionSyncPssKb` | {'int': 3538} |
| `supervisorPssKb` | {'int': 3538} |
| `uaGovernorPssKb` | {'int': 3538} |
| `unrecognizedNodeProcesses` | {'int': 3538} |
| `unrecognizedNodePssKb` | {'int': 3538} |
| `webBotAuthPssKb` | {'int': 3538} |
| `windowRouterPssKb` | {'int': 3538} |
| `xfcePanelPssKb` | {'int': 3538} |
| `xvfbPssKb` | {'int': 3538} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 844} |
| `kind` | {'str': 844} |
| `source` | {'str': 844} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3538 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
