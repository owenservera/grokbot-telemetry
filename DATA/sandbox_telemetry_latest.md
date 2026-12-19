# sandbox_telemetry_parse — 2026-12-19 06:26:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6549190 lines=14211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6389 |
| `process_role_sample` | 6389 |
| `store_fuse_start` | 1423 |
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
| `chromeBrowserPssKb` | {'int': 6389} |
| `chromeGpuPssKb` | {'int': 6389} |
| `chromeOtherPssKb` | {'int': 6389} |
| `chromeProcesses` | {'int': 6389} |
| `chromeProfiles` | {'int': 6389} |
| `chromeRendererMaxPssKb` | {'int': 6389} |
| `chromeRendererPssKb` | {'int': 6389} |
| `chromeRenderers` | {'int': 6389} |
| `chromeTabs` | {'int': 6389} |
| `chromeTabsProbedProfiles` | {'int': 6389} |
| `chromeUtilityPssKb` | {'int': 6389} |
| `desktopPssKb` | {'int': 6389} |
| `hostPssKb` | {'int': 6389} |
| `kind` | {'str': 6389} |
| `memAvailableKb` | {'int': 6389} |
| `memTotalKb` | {'int': 6389} |
| `otherPssKb` | {'int': 6389} |
| `processes` | {'int': 6389} |
| `pssFallbackProcesses` | {'int': 6389} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6389} |
| `boundedLogPssKb` | {'int': 6389} |
| `boxNodeOtherPssKb` | {'int': 6389} |
| `cookiePersistPssKb` | {'int': 6389} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6389} |
| `execDaemonWindowProcesses` | {'int': 6389} |
| `execDaemonWindowPssKb` | {'int': 6389} |
| `kind` | {'str': 6389} |
| `playwrightServerPssKb` | {'int': 6389} |
| `playwrightWorkerPssKb` | {'int': 6389} |
| `sandHostPssKb` | {'int': 6389} |
| `sessionSyncPssKb` | {'int': 6389} |
| `supervisorPssKb` | {'int': 6389} |
| `uaGovernorPssKb` | {'int': 6389} |
| `unrecognizedNodeProcesses` | {'int': 6389} |
| `unrecognizedNodePssKb` | {'int': 6389} |
| `webBotAuthPssKb` | {'int': 6389} |
| `windowRouterPssKb` | {'int': 6389} |
| `xfcePanelPssKb` | {'int': 6389} |
| `xvfbPssKb` | {'int': 6389} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1423} |
| `kind` | {'str': 1423} |
| `source` | {'str': 1423} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6389 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
