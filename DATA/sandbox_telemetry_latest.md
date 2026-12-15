# sandbox_telemetry_parse — 2026-12-15 04:26:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2240705 lines=4923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2187 |
| `process_role_sample` | 2187 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2187} |
| `chromeGpuPssKb` | {'int': 2187} |
| `chromeOtherPssKb` | {'int': 2187} |
| `chromeProcesses` | {'int': 2187} |
| `chromeProfiles` | {'int': 2187} |
| `chromeRendererMaxPssKb` | {'int': 2187} |
| `chromeRendererPssKb` | {'int': 2187} |
| `chromeRenderers` | {'int': 2187} |
| `chromeTabs` | {'int': 2187} |
| `chromeTabsProbedProfiles` | {'int': 2187} |
| `chromeUtilityPssKb` | {'int': 2187} |
| `desktopPssKb` | {'int': 2187} |
| `hostPssKb` | {'int': 2187} |
| `kind` | {'str': 2187} |
| `memAvailableKb` | {'int': 2187} |
| `memTotalKb` | {'int': 2187} |
| `otherPssKb` | {'int': 2187} |
| `processes` | {'int': 2187} |
| `pssFallbackProcesses` | {'int': 2187} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2187} |
| `boundedLogPssKb` | {'int': 2187} |
| `boxNodeOtherPssKb` | {'int': 2187} |
| `cookiePersistPssKb` | {'int': 2187} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2187} |
| `execDaemonWindowProcesses` | {'int': 2187} |
| `execDaemonWindowPssKb` | {'int': 2187} |
| `kind` | {'str': 2187} |
| `playwrightServerPssKb` | {'int': 2187} |
| `playwrightWorkerPssKb` | {'int': 2187} |
| `sandHostPssKb` | {'int': 2187} |
| `sessionSyncPssKb` | {'int': 2187} |
| `supervisorPssKb` | {'int': 2187} |
| `uaGovernorPssKb` | {'int': 2187} |
| `unrecognizedNodeProcesses` | {'int': 2187} |
| `unrecognizedNodePssKb` | {'int': 2187} |
| `webBotAuthPssKb` | {'int': 2187} |
| `windowRouterPssKb` | {'int': 2187} |
| `xfcePanelPssKb` | {'int': 2187} |
| `xvfbPssKb` | {'int': 2187} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2187 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
