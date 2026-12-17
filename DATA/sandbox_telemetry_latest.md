# sandbox_telemetry_parse — 2026-12-17 12:04:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4720796 lines=10253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4603 |
| `process_role_sample` | 4603 |
| `store_fuse_start` | 1037 |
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
| `chromeBrowserPssKb` | {'int': 4603} |
| `chromeGpuPssKb` | {'int': 4603} |
| `chromeOtherPssKb` | {'int': 4603} |
| `chromeProcesses` | {'int': 4603} |
| `chromeProfiles` | {'int': 4603} |
| `chromeRendererMaxPssKb` | {'int': 4603} |
| `chromeRendererPssKb` | {'int': 4603} |
| `chromeRenderers` | {'int': 4603} |
| `chromeTabs` | {'int': 4603} |
| `chromeTabsProbedProfiles` | {'int': 4603} |
| `chromeUtilityPssKb` | {'int': 4603} |
| `desktopPssKb` | {'int': 4603} |
| `hostPssKb` | {'int': 4603} |
| `kind` | {'str': 4603} |
| `memAvailableKb` | {'int': 4603} |
| `memTotalKb` | {'int': 4603} |
| `otherPssKb` | {'int': 4603} |
| `processes` | {'int': 4603} |
| `pssFallbackProcesses` | {'int': 4603} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4603} |
| `boundedLogPssKb` | {'int': 4603} |
| `boxNodeOtherPssKb` | {'int': 4603} |
| `cookiePersistPssKb` | {'int': 4603} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4603} |
| `execDaemonWindowProcesses` | {'int': 4603} |
| `execDaemonWindowPssKb` | {'int': 4603} |
| `kind` | {'str': 4603} |
| `playwrightServerPssKb` | {'int': 4603} |
| `playwrightWorkerPssKb` | {'int': 4603} |
| `sandHostPssKb` | {'int': 4603} |
| `sessionSyncPssKb` | {'int': 4603} |
| `supervisorPssKb` | {'int': 4603} |
| `uaGovernorPssKb` | {'int': 4603} |
| `unrecognizedNodeProcesses` | {'int': 4603} |
| `unrecognizedNodePssKb` | {'int': 4603} |
| `webBotAuthPssKb` | {'int': 4603} |
| `windowRouterPssKb` | {'int': 4603} |
| `xfcePanelPssKb` | {'int': 4603} |
| `xvfbPssKb` | {'int': 4603} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1037} |
| `kind` | {'str': 1037} |
| `source` | {'str': 1037} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4603 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
