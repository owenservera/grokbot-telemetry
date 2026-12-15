# sandbox_telemetry_parse — 2026-12-15 01:03:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2093849 lines=4605
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2044 |
| `process_role_sample` | 2044 |
| `store_fuse_start` | 509 |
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
| `chromeBrowserPssKb` | {'int': 2044} |
| `chromeGpuPssKb` | {'int': 2044} |
| `chromeOtherPssKb` | {'int': 2044} |
| `chromeProcesses` | {'int': 2044} |
| `chromeProfiles` | {'int': 2044} |
| `chromeRendererMaxPssKb` | {'int': 2044} |
| `chromeRendererPssKb` | {'int': 2044} |
| `chromeRenderers` | {'int': 2044} |
| `chromeTabs` | {'int': 2044} |
| `chromeTabsProbedProfiles` | {'int': 2044} |
| `chromeUtilityPssKb` | {'int': 2044} |
| `desktopPssKb` | {'int': 2044} |
| `hostPssKb` | {'int': 2044} |
| `kind` | {'str': 2044} |
| `memAvailableKb` | {'int': 2044} |
| `memTotalKb` | {'int': 2044} |
| `otherPssKb` | {'int': 2044} |
| `processes` | {'int': 2044} |
| `pssFallbackProcesses` | {'int': 2044} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2044} |
| `boundedLogPssKb` | {'int': 2044} |
| `boxNodeOtherPssKb` | {'int': 2044} |
| `cookiePersistPssKb` | {'int': 2044} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2044} |
| `execDaemonWindowProcesses` | {'int': 2044} |
| `execDaemonWindowPssKb` | {'int': 2044} |
| `kind` | {'str': 2044} |
| `playwrightServerPssKb` | {'int': 2044} |
| `playwrightWorkerPssKb` | {'int': 2044} |
| `sandHostPssKb` | {'int': 2044} |
| `sessionSyncPssKb` | {'int': 2044} |
| `supervisorPssKb` | {'int': 2044} |
| `uaGovernorPssKb` | {'int': 2044} |
| `unrecognizedNodeProcesses` | {'int': 2044} |
| `unrecognizedNodePssKb` | {'int': 2044} |
| `webBotAuthPssKb` | {'int': 2044} |
| `windowRouterPssKb` | {'int': 2044} |
| `xfcePanelPssKb` | {'int': 2044} |
| `xvfbPssKb` | {'int': 2044} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 509} |
| `kind` | {'str': 509} |
| `source` | {'str': 509} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2044 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
