# sandbox_telemetry_parse — 2026-12-15 13:09:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2616200 lines=5743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2552 |
| `process_role_sample` | 2552 |
| `store_fuse_start` | 631 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2552} |
| `chromeGpuPssKb` | {'int': 2552} |
| `chromeOtherPssKb` | {'int': 2552} |
| `chromeProcesses` | {'int': 2552} |
| `chromeProfiles` | {'int': 2552} |
| `chromeRendererMaxPssKb` | {'int': 2552} |
| `chromeRendererPssKb` | {'int': 2552} |
| `chromeRenderers` | {'int': 2552} |
| `chromeTabs` | {'int': 2552} |
| `chromeTabsProbedProfiles` | {'int': 2552} |
| `chromeUtilityPssKb` | {'int': 2552} |
| `desktopPssKb` | {'int': 2552} |
| `hostPssKb` | {'int': 2552} |
| `kind` | {'str': 2552} |
| `memAvailableKb` | {'int': 2552} |
| `memTotalKb` | {'int': 2552} |
| `otherPssKb` | {'int': 2552} |
| `processes` | {'int': 2552} |
| `pssFallbackProcesses` | {'int': 2552} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2552} |
| `boundedLogPssKb` | {'int': 2552} |
| `boxNodeOtherPssKb` | {'int': 2552} |
| `cookiePersistPssKb` | {'int': 2552} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2552} |
| `execDaemonWindowProcesses` | {'int': 2552} |
| `execDaemonWindowPssKb` | {'int': 2552} |
| `kind` | {'str': 2552} |
| `playwrightServerPssKb` | {'int': 2552} |
| `playwrightWorkerPssKb` | {'int': 2552} |
| `sandHostPssKb` | {'int': 2552} |
| `sessionSyncPssKb` | {'int': 2552} |
| `supervisorPssKb` | {'int': 2552} |
| `uaGovernorPssKb` | {'int': 2552} |
| `unrecognizedNodeProcesses` | {'int': 2552} |
| `unrecognizedNodePssKb` | {'int': 2552} |
| `webBotAuthPssKb` | {'int': 2552} |
| `windowRouterPssKb` | {'int': 2552} |
| `xfcePanelPssKb` | {'int': 2552} |
| `xvfbPssKb` | {'int': 2552} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 631} |
| `kind` | {'str': 631} |
| `source` | {'str': 631} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2552 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
