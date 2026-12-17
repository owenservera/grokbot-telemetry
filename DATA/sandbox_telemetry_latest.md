# sandbox_telemetry_parse — 2026-12-17 03:13:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4300593 lines=9358
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4193 |
| `process_role_sample` | 4193 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4193} |
| `chromeGpuPssKb` | {'int': 4193} |
| `chromeOtherPssKb` | {'int': 4193} |
| `chromeProcesses` | {'int': 4193} |
| `chromeProfiles` | {'int': 4193} |
| `chromeRendererMaxPssKb` | {'int': 4193} |
| `chromeRendererPssKb` | {'int': 4193} |
| `chromeRenderers` | {'int': 4193} |
| `chromeTabs` | {'int': 4193} |
| `chromeTabsProbedProfiles` | {'int': 4193} |
| `chromeUtilityPssKb` | {'int': 4193} |
| `desktopPssKb` | {'int': 4193} |
| `hostPssKb` | {'int': 4193} |
| `kind` | {'str': 4193} |
| `memAvailableKb` | {'int': 4193} |
| `memTotalKb` | {'int': 4193} |
| `otherPssKb` | {'int': 4193} |
| `processes` | {'int': 4193} |
| `pssFallbackProcesses` | {'int': 4193} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4193} |
| `boundedLogPssKb` | {'int': 4193} |
| `boxNodeOtherPssKb` | {'int': 4193} |
| `cookiePersistPssKb` | {'int': 4193} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4193} |
| `execDaemonWindowProcesses` | {'int': 4193} |
| `execDaemonWindowPssKb` | {'int': 4193} |
| `kind` | {'str': 4193} |
| `playwrightServerPssKb` | {'int': 4193} |
| `playwrightWorkerPssKb` | {'int': 4193} |
| `sandHostPssKb` | {'int': 4193} |
| `sessionSyncPssKb` | {'int': 4193} |
| `supervisorPssKb` | {'int': 4193} |
| `uaGovernorPssKb` | {'int': 4193} |
| `unrecognizedNodeProcesses` | {'int': 4193} |
| `unrecognizedNodePssKb` | {'int': 4193} |
| `webBotAuthPssKb` | {'int': 4193} |
| `windowRouterPssKb` | {'int': 4193} |
| `xfcePanelPssKb` | {'int': 4193} |
| `xvfbPssKb` | {'int': 4193} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4193 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
