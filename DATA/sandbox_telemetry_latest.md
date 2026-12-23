# sandbox_telemetry_parse — 2026-12-23 01:24:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8075504 lines=17524
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7877 |
| `process_role_sample` | 7877 |
| `store_fuse_start` | 1758 |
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
| `chromeBrowserPssKb` | {'int': 7877} |
| `chromeGpuPssKb` | {'int': 7877} |
| `chromeOtherPssKb` | {'int': 7877} |
| `chromeProcesses` | {'int': 7877} |
| `chromeProfiles` | {'int': 7877} |
| `chromeRendererMaxPssKb` | {'int': 7877} |
| `chromeRendererPssKb` | {'int': 7877} |
| `chromeRenderers` | {'int': 7877} |
| `chromeTabs` | {'int': 7877} |
| `chromeTabsProbedProfiles` | {'int': 7877} |
| `chromeUtilityPssKb` | {'int': 7877} |
| `desktopPssKb` | {'int': 7877} |
| `hostPssKb` | {'int': 7877} |
| `kind` | {'str': 7877} |
| `memAvailableKb` | {'int': 7877} |
| `memTotalKb` | {'int': 7877} |
| `otherPssKb` | {'int': 7877} |
| `processes` | {'int': 7877} |
| `pssFallbackProcesses` | {'int': 7877} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7877} |
| `boundedLogPssKb` | {'int': 7877} |
| `boxNodeOtherPssKb` | {'int': 7877} |
| `cookiePersistPssKb` | {'int': 7877} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7877} |
| `execDaemonWindowProcesses` | {'int': 7877} |
| `execDaemonWindowPssKb` | {'int': 7877} |
| `kind` | {'str': 7877} |
| `playwrightServerPssKb` | {'int': 7877} |
| `playwrightWorkerPssKb` | {'int': 7877} |
| `sandHostPssKb` | {'int': 7877} |
| `sessionSyncPssKb` | {'int': 7877} |
| `supervisorPssKb` | {'int': 7877} |
| `uaGovernorPssKb` | {'int': 7877} |
| `unrecognizedNodeProcesses` | {'int': 7877} |
| `unrecognizedNodePssKb` | {'int': 7877} |
| `webBotAuthPssKb` | {'int': 7877} |
| `windowRouterPssKb` | {'int': 7877} |
| `xfcePanelPssKb` | {'int': 7877} |
| `xvfbPssKb` | {'int': 7877} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1758} |
| `kind` | {'str': 1758} |
| `source` | {'str': 1758} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7877 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
