# sandbox_telemetry_parse — 2026-12-22 11:42:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7520580 lines=16314
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7338 |
| `process_role_sample` | 7338 |
| `store_fuse_start` | 1626 |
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
| `chromeBrowserPssKb` | {'int': 7338} |
| `chromeGpuPssKb` | {'int': 7338} |
| `chromeOtherPssKb` | {'int': 7338} |
| `chromeProcesses` | {'int': 7338} |
| `chromeProfiles` | {'int': 7338} |
| `chromeRendererMaxPssKb` | {'int': 7338} |
| `chromeRendererPssKb` | {'int': 7338} |
| `chromeRenderers` | {'int': 7338} |
| `chromeTabs` | {'int': 7338} |
| `chromeTabsProbedProfiles` | {'int': 7338} |
| `chromeUtilityPssKb` | {'int': 7338} |
| `desktopPssKb` | {'int': 7338} |
| `hostPssKb` | {'int': 7338} |
| `kind` | {'str': 7338} |
| `memAvailableKb` | {'int': 7338} |
| `memTotalKb` | {'int': 7338} |
| `otherPssKb` | {'int': 7338} |
| `processes` | {'int': 7338} |
| `pssFallbackProcesses` | {'int': 7338} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7338} |
| `boundedLogPssKb` | {'int': 7338} |
| `boxNodeOtherPssKb` | {'int': 7338} |
| `cookiePersistPssKb` | {'int': 7338} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7338} |
| `execDaemonWindowProcesses` | {'int': 7338} |
| `execDaemonWindowPssKb` | {'int': 7338} |
| `kind` | {'str': 7338} |
| `playwrightServerPssKb` | {'int': 7338} |
| `playwrightWorkerPssKb` | {'int': 7338} |
| `sandHostPssKb` | {'int': 7338} |
| `sessionSyncPssKb` | {'int': 7338} |
| `supervisorPssKb` | {'int': 7338} |
| `uaGovernorPssKb` | {'int': 7338} |
| `unrecognizedNodeProcesses` | {'int': 7338} |
| `unrecognizedNodePssKb` | {'int': 7338} |
| `webBotAuthPssKb` | {'int': 7338} |
| `windowRouterPssKb` | {'int': 7338} |
| `xfcePanelPssKb` | {'int': 7338} |
| `xvfbPssKb` | {'int': 7338} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1626} |
| `kind` | {'str': 1626} |
| `source` | {'str': 1626} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7338 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
