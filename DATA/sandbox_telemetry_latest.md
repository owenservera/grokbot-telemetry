# sandbox_telemetry_parse — 2026-12-14 15:12:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1674991 lines=3701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1636 |
| `process_role_sample` | 1636 |
| `store_fuse_start` | 421 |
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
| `chromeBrowserPssKb` | {'int': 1636} |
| `chromeGpuPssKb` | {'int': 1636} |
| `chromeOtherPssKb` | {'int': 1636} |
| `chromeProcesses` | {'int': 1636} |
| `chromeProfiles` | {'int': 1636} |
| `chromeRendererMaxPssKb` | {'int': 1636} |
| `chromeRendererPssKb` | {'int': 1636} |
| `chromeRenderers` | {'int': 1636} |
| `chromeTabs` | {'int': 1636} |
| `chromeTabsProbedProfiles` | {'int': 1636} |
| `chromeUtilityPssKb` | {'int': 1636} |
| `desktopPssKb` | {'int': 1636} |
| `hostPssKb` | {'int': 1636} |
| `kind` | {'str': 1636} |
| `memAvailableKb` | {'int': 1636} |
| `memTotalKb` | {'int': 1636} |
| `otherPssKb` | {'int': 1636} |
| `processes` | {'int': 1636} |
| `pssFallbackProcesses` | {'int': 1636} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1636} |
| `boundedLogPssKb` | {'int': 1636} |
| `boxNodeOtherPssKb` | {'int': 1636} |
| `cookiePersistPssKb` | {'int': 1636} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1636} |
| `execDaemonWindowProcesses` | {'int': 1636} |
| `execDaemonWindowPssKb` | {'int': 1636} |
| `kind` | {'str': 1636} |
| `playwrightServerPssKb` | {'int': 1636} |
| `playwrightWorkerPssKb` | {'int': 1636} |
| `sandHostPssKb` | {'int': 1636} |
| `sessionSyncPssKb` | {'int': 1636} |
| `supervisorPssKb` | {'int': 1636} |
| `uaGovernorPssKb` | {'int': 1636} |
| `unrecognizedNodeProcesses` | {'int': 1636} |
| `unrecognizedNodePssKb` | {'int': 1636} |
| `webBotAuthPssKb` | {'int': 1636} |
| `windowRouterPssKb` | {'int': 1636} |
| `xfcePanelPssKb` | {'int': 1636} |
| `xvfbPssKb` | {'int': 1636} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 421} |
| `kind` | {'str': 421} |
| `source` | {'str': 421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1636 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
