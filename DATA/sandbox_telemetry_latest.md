# sandbox_telemetry_parse — 2026-12-23 06:29:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8297729 lines=17995
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8094 |
| `process_role_sample` | 8094 |
| `store_fuse_start` | 1795 |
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
| `chromeBrowserPssKb` | {'int': 8094} |
| `chromeGpuPssKb` | {'int': 8094} |
| `chromeOtherPssKb` | {'int': 8094} |
| `chromeProcesses` | {'int': 8094} |
| `chromeProfiles` | {'int': 8094} |
| `chromeRendererMaxPssKb` | {'int': 8094} |
| `chromeRendererPssKb` | {'int': 8094} |
| `chromeRenderers` | {'int': 8094} |
| `chromeTabs` | {'int': 8094} |
| `chromeTabsProbedProfiles` | {'int': 8094} |
| `chromeUtilityPssKb` | {'int': 8094} |
| `desktopPssKb` | {'int': 8094} |
| `hostPssKb` | {'int': 8094} |
| `kind` | {'str': 8094} |
| `memAvailableKb` | {'int': 8094} |
| `memTotalKb` | {'int': 8094} |
| `otherPssKb` | {'int': 8094} |
| `processes` | {'int': 8094} |
| `pssFallbackProcesses` | {'int': 8094} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8094} |
| `boundedLogPssKb` | {'int': 8094} |
| `boxNodeOtherPssKb` | {'int': 8094} |
| `cookiePersistPssKb` | {'int': 8094} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8094} |
| `execDaemonWindowProcesses` | {'int': 8094} |
| `execDaemonWindowPssKb` | {'int': 8094} |
| `kind` | {'str': 8094} |
| `playwrightServerPssKb` | {'int': 8094} |
| `playwrightWorkerPssKb` | {'int': 8094} |
| `sandHostPssKb` | {'int': 8094} |
| `sessionSyncPssKb` | {'int': 8094} |
| `supervisorPssKb` | {'int': 8094} |
| `uaGovernorPssKb` | {'int': 8094} |
| `unrecognizedNodeProcesses` | {'int': 8094} |
| `unrecognizedNodePssKb` | {'int': 8094} |
| `webBotAuthPssKb` | {'int': 8094} |
| `windowRouterPssKb` | {'int': 8094} |
| `xfcePanelPssKb` | {'int': 8094} |
| `xvfbPssKb` | {'int': 8094} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1795} |
| `kind` | {'str': 1795} |
| `source` | {'str': 1795} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8094 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
