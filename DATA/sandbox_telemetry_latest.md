# sandbox_telemetry_parse — 2026-12-17 14:28:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4830687 lines=10490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4710 |
| `process_role_sample` | 4710 |
| `store_fuse_start` | 1060 |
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
| `chromeBrowserPssKb` | {'int': 4710} |
| `chromeGpuPssKb` | {'int': 4710} |
| `chromeOtherPssKb` | {'int': 4710} |
| `chromeProcesses` | {'int': 4710} |
| `chromeProfiles` | {'int': 4710} |
| `chromeRendererMaxPssKb` | {'int': 4710} |
| `chromeRendererPssKb` | {'int': 4710} |
| `chromeRenderers` | {'int': 4710} |
| `chromeTabs` | {'int': 4710} |
| `chromeTabsProbedProfiles` | {'int': 4710} |
| `chromeUtilityPssKb` | {'int': 4710} |
| `desktopPssKb` | {'int': 4710} |
| `hostPssKb` | {'int': 4710} |
| `kind` | {'str': 4710} |
| `memAvailableKb` | {'int': 4710} |
| `memTotalKb` | {'int': 4710} |
| `otherPssKb` | {'int': 4710} |
| `processes` | {'int': 4710} |
| `pssFallbackProcesses` | {'int': 4710} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4710} |
| `boundedLogPssKb` | {'int': 4710} |
| `boxNodeOtherPssKb` | {'int': 4710} |
| `cookiePersistPssKb` | {'int': 4710} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4710} |
| `execDaemonWindowProcesses` | {'int': 4710} |
| `execDaemonWindowPssKb` | {'int': 4710} |
| `kind` | {'str': 4710} |
| `playwrightServerPssKb` | {'int': 4710} |
| `playwrightWorkerPssKb` | {'int': 4710} |
| `sandHostPssKb` | {'int': 4710} |
| `sessionSyncPssKb` | {'int': 4710} |
| `supervisorPssKb` | {'int': 4710} |
| `uaGovernorPssKb` | {'int': 4710} |
| `unrecognizedNodeProcesses` | {'int': 4710} |
| `unrecognizedNodePssKb` | {'int': 4710} |
| `webBotAuthPssKb` | {'int': 4710} |
| `windowRouterPssKb` | {'int': 4710} |
| `xfcePanelPssKb` | {'int': 4710} |
| `xvfbPssKb` | {'int': 4710} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1060} |
| `kind` | {'str': 1060} |
| `source` | {'str': 1060} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4710 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
