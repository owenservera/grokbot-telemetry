# sandbox_telemetry_parse — 2026-12-16 11:54:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3599430 lines=7864
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3509 |
| `process_role_sample` | 3509 |
| `store_fuse_start` | 836 |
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
| `chromeBrowserPssKb` | {'int': 3509} |
| `chromeGpuPssKb` | {'int': 3509} |
| `chromeOtherPssKb` | {'int': 3509} |
| `chromeProcesses` | {'int': 3509} |
| `chromeProfiles` | {'int': 3509} |
| `chromeRendererMaxPssKb` | {'int': 3509} |
| `chromeRendererPssKb` | {'int': 3509} |
| `chromeRenderers` | {'int': 3509} |
| `chromeTabs` | {'int': 3509} |
| `chromeTabsProbedProfiles` | {'int': 3509} |
| `chromeUtilityPssKb` | {'int': 3509} |
| `desktopPssKb` | {'int': 3509} |
| `hostPssKb` | {'int': 3509} |
| `kind` | {'str': 3509} |
| `memAvailableKb` | {'int': 3509} |
| `memTotalKb` | {'int': 3509} |
| `otherPssKb` | {'int': 3509} |
| `processes` | {'int': 3509} |
| `pssFallbackProcesses` | {'int': 3509} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3509} |
| `boundedLogPssKb` | {'int': 3509} |
| `boxNodeOtherPssKb` | {'int': 3509} |
| `cookiePersistPssKb` | {'int': 3509} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3509} |
| `execDaemonWindowProcesses` | {'int': 3509} |
| `execDaemonWindowPssKb` | {'int': 3509} |
| `kind` | {'str': 3509} |
| `playwrightServerPssKb` | {'int': 3509} |
| `playwrightWorkerPssKb` | {'int': 3509} |
| `sandHostPssKb` | {'int': 3509} |
| `sessionSyncPssKb` | {'int': 3509} |
| `supervisorPssKb` | {'int': 3509} |
| `uaGovernorPssKb` | {'int': 3509} |
| `unrecognizedNodeProcesses` | {'int': 3509} |
| `unrecognizedNodePssKb` | {'int': 3509} |
| `webBotAuthPssKb` | {'int': 3509} |
| `windowRouterPssKb` | {'int': 3509} |
| `xfcePanelPssKb` | {'int': 3509} |
| `xvfbPssKb` | {'int': 3509} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 836} |
| `kind` | {'str': 836} |
| `source` | {'str': 836} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3509 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
