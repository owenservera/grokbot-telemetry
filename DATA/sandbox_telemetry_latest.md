# sandbox_telemetry_parse — 2026-12-16 22:59:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4108643 lines=8946
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4006 |
| `process_role_sample` | 4006 |
| `store_fuse_start` | 924 |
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
| `chromeBrowserPssKb` | {'int': 4006} |
| `chromeGpuPssKb` | {'int': 4006} |
| `chromeOtherPssKb` | {'int': 4006} |
| `chromeProcesses` | {'int': 4006} |
| `chromeProfiles` | {'int': 4006} |
| `chromeRendererMaxPssKb` | {'int': 4006} |
| `chromeRendererPssKb` | {'int': 4006} |
| `chromeRenderers` | {'int': 4006} |
| `chromeTabs` | {'int': 4006} |
| `chromeTabsProbedProfiles` | {'int': 4006} |
| `chromeUtilityPssKb` | {'int': 4006} |
| `desktopPssKb` | {'int': 4006} |
| `hostPssKb` | {'int': 4006} |
| `kind` | {'str': 4006} |
| `memAvailableKb` | {'int': 4006} |
| `memTotalKb` | {'int': 4006} |
| `otherPssKb` | {'int': 4006} |
| `processes` | {'int': 4006} |
| `pssFallbackProcesses` | {'int': 4006} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4006} |
| `boundedLogPssKb` | {'int': 4006} |
| `boxNodeOtherPssKb` | {'int': 4006} |
| `cookiePersistPssKb` | {'int': 4006} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4006} |
| `execDaemonWindowProcesses` | {'int': 4006} |
| `execDaemonWindowPssKb` | {'int': 4006} |
| `kind` | {'str': 4006} |
| `playwrightServerPssKb` | {'int': 4006} |
| `playwrightWorkerPssKb` | {'int': 4006} |
| `sandHostPssKb` | {'int': 4006} |
| `sessionSyncPssKb` | {'int': 4006} |
| `supervisorPssKb` | {'int': 4006} |
| `uaGovernorPssKb` | {'int': 4006} |
| `unrecognizedNodeProcesses` | {'int': 4006} |
| `unrecognizedNodePssKb` | {'int': 4006} |
| `webBotAuthPssKb` | {'int': 4006} |
| `windowRouterPssKb` | {'int': 4006} |
| `xfcePanelPssKb` | {'int': 4006} |
| `xvfbPssKb` | {'int': 4006} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 924} |
| `kind` | {'str': 924} |
| `source` | {'str': 924} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4006 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
