# sandbox_telemetry_parse — 2026-12-14 16:52:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1753833 lines=3868
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1713 |
| `process_role_sample` | 1713 |
| `store_fuse_start` | 434 |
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
| `chromeBrowserPssKb` | {'int': 1713} |
| `chromeGpuPssKb` | {'int': 1713} |
| `chromeOtherPssKb` | {'int': 1713} |
| `chromeProcesses` | {'int': 1713} |
| `chromeProfiles` | {'int': 1713} |
| `chromeRendererMaxPssKb` | {'int': 1713} |
| `chromeRendererPssKb` | {'int': 1713} |
| `chromeRenderers` | {'int': 1713} |
| `chromeTabs` | {'int': 1713} |
| `chromeTabsProbedProfiles` | {'int': 1713} |
| `chromeUtilityPssKb` | {'int': 1713} |
| `desktopPssKb` | {'int': 1713} |
| `hostPssKb` | {'int': 1713} |
| `kind` | {'str': 1713} |
| `memAvailableKb` | {'int': 1713} |
| `memTotalKb` | {'int': 1713} |
| `otherPssKb` | {'int': 1713} |
| `processes` | {'int': 1713} |
| `pssFallbackProcesses` | {'int': 1713} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1713} |
| `boundedLogPssKb` | {'int': 1713} |
| `boxNodeOtherPssKb` | {'int': 1713} |
| `cookiePersistPssKb` | {'int': 1713} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1713} |
| `execDaemonWindowProcesses` | {'int': 1713} |
| `execDaemonWindowPssKb` | {'int': 1713} |
| `kind` | {'str': 1713} |
| `playwrightServerPssKb` | {'int': 1713} |
| `playwrightWorkerPssKb` | {'int': 1713} |
| `sandHostPssKb` | {'int': 1713} |
| `sessionSyncPssKb` | {'int': 1713} |
| `supervisorPssKb` | {'int': 1713} |
| `uaGovernorPssKb` | {'int': 1713} |
| `unrecognizedNodeProcesses` | {'int': 1713} |
| `unrecognizedNodePssKb` | {'int': 1713} |
| `webBotAuthPssKb` | {'int': 1713} |
| `windowRouterPssKb` | {'int': 1713} |
| `xfcePanelPssKb` | {'int': 1713} |
| `xvfbPssKb` | {'int': 1713} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 434} |
| `kind` | {'str': 434} |
| `source` | {'str': 434} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1713 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
