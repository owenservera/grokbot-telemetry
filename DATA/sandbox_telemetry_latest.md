# sandbox_telemetry_parse — 2026-12-18 17:18:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5985924 lines=12989
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5838 |
| `process_role_sample` | 5838 |
| `store_fuse_start` | 1303 |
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
| `chromeBrowserPssKb` | {'int': 5838} |
| `chromeGpuPssKb` | {'int': 5838} |
| `chromeOtherPssKb` | {'int': 5838} |
| `chromeProcesses` | {'int': 5838} |
| `chromeProfiles` | {'int': 5838} |
| `chromeRendererMaxPssKb` | {'int': 5838} |
| `chromeRendererPssKb` | {'int': 5838} |
| `chromeRenderers` | {'int': 5838} |
| `chromeTabs` | {'int': 5838} |
| `chromeTabsProbedProfiles` | {'int': 5838} |
| `chromeUtilityPssKb` | {'int': 5838} |
| `desktopPssKb` | {'int': 5838} |
| `hostPssKb` | {'int': 5838} |
| `kind` | {'str': 5838} |
| `memAvailableKb` | {'int': 5838} |
| `memTotalKb` | {'int': 5838} |
| `otherPssKb` | {'int': 5838} |
| `processes` | {'int': 5838} |
| `pssFallbackProcesses` | {'int': 5838} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5838} |
| `boundedLogPssKb` | {'int': 5838} |
| `boxNodeOtherPssKb` | {'int': 5838} |
| `cookiePersistPssKb` | {'int': 5838} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5838} |
| `execDaemonWindowProcesses` | {'int': 5838} |
| `execDaemonWindowPssKb` | {'int': 5838} |
| `kind` | {'str': 5838} |
| `playwrightServerPssKb` | {'int': 5838} |
| `playwrightWorkerPssKb` | {'int': 5838} |
| `sandHostPssKb` | {'int': 5838} |
| `sessionSyncPssKb` | {'int': 5838} |
| `supervisorPssKb` | {'int': 5838} |
| `uaGovernorPssKb` | {'int': 5838} |
| `unrecognizedNodeProcesses` | {'int': 5838} |
| `unrecognizedNodePssKb` | {'int': 5838} |
| `webBotAuthPssKb` | {'int': 5838} |
| `windowRouterPssKb` | {'int': 5838} |
| `xfcePanelPssKb` | {'int': 5838} |
| `xvfbPssKb` | {'int': 5838} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1303} |
| `kind` | {'str': 1303} |
| `source` | {'str': 1303} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5838 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
