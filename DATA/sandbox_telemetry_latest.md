# sandbox_telemetry_parse — 2026-12-18 09:00:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5649156 lines=12254
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5509 |
| `process_role_sample` | 5509 |
| `store_fuse_start` | 1226 |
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
| `chromeBrowserPssKb` | {'int': 5509} |
| `chromeGpuPssKb` | {'int': 5509} |
| `chromeOtherPssKb` | {'int': 5509} |
| `chromeProcesses` | {'int': 5509} |
| `chromeProfiles` | {'int': 5509} |
| `chromeRendererMaxPssKb` | {'int': 5509} |
| `chromeRendererPssKb` | {'int': 5509} |
| `chromeRenderers` | {'int': 5509} |
| `chromeTabs` | {'int': 5509} |
| `chromeTabsProbedProfiles` | {'int': 5509} |
| `chromeUtilityPssKb` | {'int': 5509} |
| `desktopPssKb` | {'int': 5509} |
| `hostPssKb` | {'int': 5509} |
| `kind` | {'str': 5509} |
| `memAvailableKb` | {'int': 5509} |
| `memTotalKb` | {'int': 5509} |
| `otherPssKb` | {'int': 5509} |
| `processes` | {'int': 5509} |
| `pssFallbackProcesses` | {'int': 5509} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5509} |
| `boundedLogPssKb` | {'int': 5509} |
| `boxNodeOtherPssKb` | {'int': 5509} |
| `cookiePersistPssKb` | {'int': 5509} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5509} |
| `execDaemonWindowProcesses` | {'int': 5509} |
| `execDaemonWindowPssKb` | {'int': 5509} |
| `kind` | {'str': 5509} |
| `playwrightServerPssKb` | {'int': 5509} |
| `playwrightWorkerPssKb` | {'int': 5509} |
| `sandHostPssKb` | {'int': 5509} |
| `sessionSyncPssKb` | {'int': 5509} |
| `supervisorPssKb` | {'int': 5509} |
| `uaGovernorPssKb` | {'int': 5509} |
| `unrecognizedNodeProcesses` | {'int': 5509} |
| `unrecognizedNodePssKb` | {'int': 5509} |
| `webBotAuthPssKb` | {'int': 5509} |
| `windowRouterPssKb` | {'int': 5509} |
| `xfcePanelPssKb` | {'int': 5509} |
| `xvfbPssKb` | {'int': 5509} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1226} |
| `kind` | {'str': 1226} |
| `source` | {'str': 1226} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5509 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
