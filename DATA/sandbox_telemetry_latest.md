# sandbox_telemetry_parse — 2026-12-15 22:33:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3031884 lines=6636
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2957 |
| `process_role_sample` | 2957 |
| `store_fuse_start` | 712 |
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
| `chromeBrowserPssKb` | {'int': 2957} |
| `chromeGpuPssKb` | {'int': 2957} |
| `chromeOtherPssKb` | {'int': 2957} |
| `chromeProcesses` | {'int': 2957} |
| `chromeProfiles` | {'int': 2957} |
| `chromeRendererMaxPssKb` | {'int': 2957} |
| `chromeRendererPssKb` | {'int': 2957} |
| `chromeRenderers` | {'int': 2957} |
| `chromeTabs` | {'int': 2957} |
| `chromeTabsProbedProfiles` | {'int': 2957} |
| `chromeUtilityPssKb` | {'int': 2957} |
| `desktopPssKb` | {'int': 2957} |
| `hostPssKb` | {'int': 2957} |
| `kind` | {'str': 2957} |
| `memAvailableKb` | {'int': 2957} |
| `memTotalKb` | {'int': 2957} |
| `otherPssKb` | {'int': 2957} |
| `processes` | {'int': 2957} |
| `pssFallbackProcesses` | {'int': 2957} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2957} |
| `boundedLogPssKb` | {'int': 2957} |
| `boxNodeOtherPssKb` | {'int': 2957} |
| `cookiePersistPssKb` | {'int': 2957} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2957} |
| `execDaemonWindowProcesses` | {'int': 2957} |
| `execDaemonWindowPssKb` | {'int': 2957} |
| `kind` | {'str': 2957} |
| `playwrightServerPssKb` | {'int': 2957} |
| `playwrightWorkerPssKb` | {'int': 2957} |
| `sandHostPssKb` | {'int': 2957} |
| `sessionSyncPssKb` | {'int': 2957} |
| `supervisorPssKb` | {'int': 2957} |
| `uaGovernorPssKb` | {'int': 2957} |
| `unrecognizedNodeProcesses` | {'int': 2957} |
| `unrecognizedNodePssKb` | {'int': 2957} |
| `webBotAuthPssKb` | {'int': 2957} |
| `windowRouterPssKb` | {'int': 2957} |
| `xfcePanelPssKb` | {'int': 2957} |
| `xvfbPssKb` | {'int': 2957} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 712} |
| `kind` | {'str': 712} |
| `source` | {'str': 712} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2957 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
