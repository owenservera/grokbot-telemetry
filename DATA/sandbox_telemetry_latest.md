# sandbox_telemetry_parse — 2026-12-17 14:37:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4836904 lines=10504
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4716 |
| `process_role_sample` | 4716 |
| `store_fuse_start` | 1062 |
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
| `chromeBrowserPssKb` | {'int': 4716} |
| `chromeGpuPssKb` | {'int': 4716} |
| `chromeOtherPssKb` | {'int': 4716} |
| `chromeProcesses` | {'int': 4716} |
| `chromeProfiles` | {'int': 4716} |
| `chromeRendererMaxPssKb` | {'int': 4716} |
| `chromeRendererPssKb` | {'int': 4716} |
| `chromeRenderers` | {'int': 4716} |
| `chromeTabs` | {'int': 4716} |
| `chromeTabsProbedProfiles` | {'int': 4716} |
| `chromeUtilityPssKb` | {'int': 4716} |
| `desktopPssKb` | {'int': 4716} |
| `hostPssKb` | {'int': 4716} |
| `kind` | {'str': 4716} |
| `memAvailableKb` | {'int': 4716} |
| `memTotalKb` | {'int': 4716} |
| `otherPssKb` | {'int': 4716} |
| `processes` | {'int': 4716} |
| `pssFallbackProcesses` | {'int': 4716} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4716} |
| `boundedLogPssKb` | {'int': 4716} |
| `boxNodeOtherPssKb` | {'int': 4716} |
| `cookiePersistPssKb` | {'int': 4716} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4716} |
| `execDaemonWindowProcesses` | {'int': 4716} |
| `execDaemonWindowPssKb` | {'int': 4716} |
| `kind` | {'str': 4716} |
| `playwrightServerPssKb` | {'int': 4716} |
| `playwrightWorkerPssKb` | {'int': 4716} |
| `sandHostPssKb` | {'int': 4716} |
| `sessionSyncPssKb` | {'int': 4716} |
| `supervisorPssKb` | {'int': 4716} |
| `uaGovernorPssKb` | {'int': 4716} |
| `unrecognizedNodeProcesses` | {'int': 4716} |
| `unrecognizedNodePssKb` | {'int': 4716} |
| `webBotAuthPssKb` | {'int': 4716} |
| `windowRouterPssKb` | {'int': 4716} |
| `xfcePanelPssKb` | {'int': 4716} |
| `xvfbPssKb` | {'int': 4716} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1062} |
| `kind` | {'str': 1062} |
| `source` | {'str': 1062} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4716 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
