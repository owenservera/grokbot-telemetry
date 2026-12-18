# sandbox_telemetry_parse — 2026-12-18 07:07:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5561462 lines=12066
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5423 |
| `process_role_sample` | 5423 |
| `store_fuse_start` | 1210 |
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
| `chromeBrowserPssKb` | {'int': 5423} |
| `chromeGpuPssKb` | {'int': 5423} |
| `chromeOtherPssKb` | {'int': 5423} |
| `chromeProcesses` | {'int': 5423} |
| `chromeProfiles` | {'int': 5423} |
| `chromeRendererMaxPssKb` | {'int': 5423} |
| `chromeRendererPssKb` | {'int': 5423} |
| `chromeRenderers` | {'int': 5423} |
| `chromeTabs` | {'int': 5423} |
| `chromeTabsProbedProfiles` | {'int': 5423} |
| `chromeUtilityPssKb` | {'int': 5423} |
| `desktopPssKb` | {'int': 5423} |
| `hostPssKb` | {'int': 5423} |
| `kind` | {'str': 5423} |
| `memAvailableKb` | {'int': 5423} |
| `memTotalKb` | {'int': 5423} |
| `otherPssKb` | {'int': 5423} |
| `processes` | {'int': 5423} |
| `pssFallbackProcesses` | {'int': 5423} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5423} |
| `boundedLogPssKb` | {'int': 5423} |
| `boxNodeOtherPssKb` | {'int': 5423} |
| `cookiePersistPssKb` | {'int': 5423} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5423} |
| `execDaemonWindowProcesses` | {'int': 5423} |
| `execDaemonWindowPssKb` | {'int': 5423} |
| `kind` | {'str': 5423} |
| `playwrightServerPssKb` | {'int': 5423} |
| `playwrightWorkerPssKb` | {'int': 5423} |
| `sandHostPssKb` | {'int': 5423} |
| `sessionSyncPssKb` | {'int': 5423} |
| `supervisorPssKb` | {'int': 5423} |
| `uaGovernorPssKb` | {'int': 5423} |
| `unrecognizedNodeProcesses` | {'int': 5423} |
| `unrecognizedNodePssKb` | {'int': 5423} |
| `webBotAuthPssKb` | {'int': 5423} |
| `windowRouterPssKb` | {'int': 5423} |
| `xfcePanelPssKb` | {'int': 5423} |
| `xvfbPssKb` | {'int': 5423} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1210} |
| `kind` | {'str': 1210} |
| `source` | {'str': 1210} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5423 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
