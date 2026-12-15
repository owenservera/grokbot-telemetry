# sandbox_telemetry_parse — 2026-12-15 01:16:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2107055 lines=4632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2057 |
| `process_role_sample` | 2057 |
| `store_fuse_start` | 510 |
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
| `chromeBrowserPssKb` | {'int': 2057} |
| `chromeGpuPssKb` | {'int': 2057} |
| `chromeOtherPssKb` | {'int': 2057} |
| `chromeProcesses` | {'int': 2057} |
| `chromeProfiles` | {'int': 2057} |
| `chromeRendererMaxPssKb` | {'int': 2057} |
| `chromeRendererPssKb` | {'int': 2057} |
| `chromeRenderers` | {'int': 2057} |
| `chromeTabs` | {'int': 2057} |
| `chromeTabsProbedProfiles` | {'int': 2057} |
| `chromeUtilityPssKb` | {'int': 2057} |
| `desktopPssKb` | {'int': 2057} |
| `hostPssKb` | {'int': 2057} |
| `kind` | {'str': 2057} |
| `memAvailableKb` | {'int': 2057} |
| `memTotalKb` | {'int': 2057} |
| `otherPssKb` | {'int': 2057} |
| `processes` | {'int': 2057} |
| `pssFallbackProcesses` | {'int': 2057} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2057} |
| `boundedLogPssKb` | {'int': 2057} |
| `boxNodeOtherPssKb` | {'int': 2057} |
| `cookiePersistPssKb` | {'int': 2057} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2057} |
| `execDaemonWindowProcesses` | {'int': 2057} |
| `execDaemonWindowPssKb` | {'int': 2057} |
| `kind` | {'str': 2057} |
| `playwrightServerPssKb` | {'int': 2057} |
| `playwrightWorkerPssKb` | {'int': 2057} |
| `sandHostPssKb` | {'int': 2057} |
| `sessionSyncPssKb` | {'int': 2057} |
| `supervisorPssKb` | {'int': 2057} |
| `uaGovernorPssKb` | {'int': 2057} |
| `unrecognizedNodeProcesses` | {'int': 2057} |
| `unrecognizedNodePssKb` | {'int': 2057} |
| `webBotAuthPssKb` | {'int': 2057} |
| `windowRouterPssKb` | {'int': 2057} |
| `xfcePanelPssKb` | {'int': 2057} |
| `xvfbPssKb` | {'int': 2057} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 510} |
| `kind` | {'str': 510} |
| `source` | {'str': 510} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2057 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
