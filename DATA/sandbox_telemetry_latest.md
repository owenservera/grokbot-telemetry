# sandbox_telemetry_parse — 2026-12-23 04:41:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8216941 lines=17825
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8015 |
| `process_role_sample` | 8015 |
| `store_fuse_start` | 1783 |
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
| `chromeBrowserPssKb` | {'int': 8015} |
| `chromeGpuPssKb` | {'int': 8015} |
| `chromeOtherPssKb` | {'int': 8015} |
| `chromeProcesses` | {'int': 8015} |
| `chromeProfiles` | {'int': 8015} |
| `chromeRendererMaxPssKb` | {'int': 8015} |
| `chromeRendererPssKb` | {'int': 8015} |
| `chromeRenderers` | {'int': 8015} |
| `chromeTabs` | {'int': 8015} |
| `chromeTabsProbedProfiles` | {'int': 8015} |
| `chromeUtilityPssKb` | {'int': 8015} |
| `desktopPssKb` | {'int': 8015} |
| `hostPssKb` | {'int': 8015} |
| `kind` | {'str': 8015} |
| `memAvailableKb` | {'int': 8015} |
| `memTotalKb` | {'int': 8015} |
| `otherPssKb` | {'int': 8015} |
| `processes` | {'int': 8015} |
| `pssFallbackProcesses` | {'int': 8015} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8015} |
| `boundedLogPssKb` | {'int': 8015} |
| `boxNodeOtherPssKb` | {'int': 8015} |
| `cookiePersistPssKb` | {'int': 8015} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8015} |
| `execDaemonWindowProcesses` | {'int': 8015} |
| `execDaemonWindowPssKb` | {'int': 8015} |
| `kind` | {'str': 8015} |
| `playwrightServerPssKb` | {'int': 8015} |
| `playwrightWorkerPssKb` | {'int': 8015} |
| `sandHostPssKb` | {'int': 8015} |
| `sessionSyncPssKb` | {'int': 8015} |
| `supervisorPssKb` | {'int': 8015} |
| `uaGovernorPssKb` | {'int': 8015} |
| `unrecognizedNodeProcesses` | {'int': 8015} |
| `unrecognizedNodePssKb` | {'int': 8015} |
| `webBotAuthPssKb` | {'int': 8015} |
| `windowRouterPssKb` | {'int': 8015} |
| `xfcePanelPssKb` | {'int': 8015} |
| `xvfbPssKb` | {'int': 8015} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1783} |
| `kind` | {'str': 1783} |
| `source` | {'str': 1783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8015 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
