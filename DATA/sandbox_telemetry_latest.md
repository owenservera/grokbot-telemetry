# sandbox_telemetry_parse — 2026-12-21 15:28:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6672050 lines=14474
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6509 |
| `process_role_sample` | 6509 |
| `store_fuse_start` | 1444 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6509} |
| `chromeGpuPssKb` | {'int': 6509} |
| `chromeOtherPssKb` | {'int': 6509} |
| `chromeProcesses` | {'int': 6509} |
| `chromeProfiles` | {'int': 6509} |
| `chromeRendererMaxPssKb` | {'int': 6509} |
| `chromeRendererPssKb` | {'int': 6509} |
| `chromeRenderers` | {'int': 6509} |
| `chromeTabs` | {'int': 6509} |
| `chromeTabsProbedProfiles` | {'int': 6509} |
| `chromeUtilityPssKb` | {'int': 6509} |
| `desktopPssKb` | {'int': 6509} |
| `hostPssKb` | {'int': 6509} |
| `kind` | {'str': 6509} |
| `memAvailableKb` | {'int': 6509} |
| `memTotalKb` | {'int': 6509} |
| `otherPssKb` | {'int': 6509} |
| `processes` | {'int': 6509} |
| `pssFallbackProcesses` | {'int': 6509} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6509} |
| `boundedLogPssKb` | {'int': 6509} |
| `boxNodeOtherPssKb` | {'int': 6509} |
| `cookiePersistPssKb` | {'int': 6509} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6509} |
| `execDaemonWindowProcesses` | {'int': 6509} |
| `execDaemonWindowPssKb` | {'int': 6509} |
| `kind` | {'str': 6509} |
| `playwrightServerPssKb` | {'int': 6509} |
| `playwrightWorkerPssKb` | {'int': 6509} |
| `sandHostPssKb` | {'int': 6509} |
| `sessionSyncPssKb` | {'int': 6509} |
| `supervisorPssKb` | {'int': 6509} |
| `uaGovernorPssKb` | {'int': 6509} |
| `unrecognizedNodeProcesses` | {'int': 6509} |
| `unrecognizedNodePssKb` | {'int': 6509} |
| `webBotAuthPssKb` | {'int': 6509} |
| `windowRouterPssKb` | {'int': 6509} |
| `xfcePanelPssKb` | {'int': 6509} |
| `xvfbPssKb` | {'int': 6509} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1444} |
| `kind` | {'str': 1444} |
| `source` | {'str': 1444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6509 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
