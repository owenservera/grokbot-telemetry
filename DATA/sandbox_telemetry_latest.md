# sandbox_telemetry_parse — 2026-12-22 06:05:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7304178 lines=15838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7128 |
| `process_role_sample` | 7128 |
| `store_fuse_start` | 1570 |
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
| `chromeBrowserPssKb` | {'int': 7128} |
| `chromeGpuPssKb` | {'int': 7128} |
| `chromeOtherPssKb` | {'int': 7128} |
| `chromeProcesses` | {'int': 7128} |
| `chromeProfiles` | {'int': 7128} |
| `chromeRendererMaxPssKb` | {'int': 7128} |
| `chromeRendererPssKb` | {'int': 7128} |
| `chromeRenderers` | {'int': 7128} |
| `chromeTabs` | {'int': 7128} |
| `chromeTabsProbedProfiles` | {'int': 7128} |
| `chromeUtilityPssKb` | {'int': 7128} |
| `desktopPssKb` | {'int': 7128} |
| `hostPssKb` | {'int': 7128} |
| `kind` | {'str': 7128} |
| `memAvailableKb` | {'int': 7128} |
| `memTotalKb` | {'int': 7128} |
| `otherPssKb` | {'int': 7128} |
| `processes` | {'int': 7128} |
| `pssFallbackProcesses` | {'int': 7128} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7128} |
| `boundedLogPssKb` | {'int': 7128} |
| `boxNodeOtherPssKb` | {'int': 7128} |
| `cookiePersistPssKb` | {'int': 7128} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7128} |
| `execDaemonWindowProcesses` | {'int': 7128} |
| `execDaemonWindowPssKb` | {'int': 7128} |
| `kind` | {'str': 7128} |
| `playwrightServerPssKb` | {'int': 7128} |
| `playwrightWorkerPssKb` | {'int': 7128} |
| `sandHostPssKb` | {'int': 7128} |
| `sessionSyncPssKb` | {'int': 7128} |
| `supervisorPssKb` | {'int': 7128} |
| `uaGovernorPssKb` | {'int': 7128} |
| `unrecognizedNodeProcesses` | {'int': 7128} |
| `unrecognizedNodePssKb` | {'int': 7128} |
| `webBotAuthPssKb` | {'int': 7128} |
| `windowRouterPssKb` | {'int': 7128} |
| `xfcePanelPssKb` | {'int': 7128} |
| `xvfbPssKb` | {'int': 7128} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1570} |
| `kind` | {'str': 1570} |
| `source` | {'str': 1570} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7128 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
