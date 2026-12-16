# sandbox_telemetry_parse — 2026-12-16 17:45:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3872531 lines=8438
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3776 |
| `process_role_sample` | 3776 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 3776} |
| `chromeGpuPssKb` | {'int': 3776} |
| `chromeOtherPssKb` | {'int': 3776} |
| `chromeProcesses` | {'int': 3776} |
| `chromeProfiles` | {'int': 3776} |
| `chromeRendererMaxPssKb` | {'int': 3776} |
| `chromeRendererPssKb` | {'int': 3776} |
| `chromeRenderers` | {'int': 3776} |
| `chromeTabs` | {'int': 3776} |
| `chromeTabsProbedProfiles` | {'int': 3776} |
| `chromeUtilityPssKb` | {'int': 3776} |
| `desktopPssKb` | {'int': 3776} |
| `hostPssKb` | {'int': 3776} |
| `kind` | {'str': 3776} |
| `memAvailableKb` | {'int': 3776} |
| `memTotalKb` | {'int': 3776} |
| `otherPssKb` | {'int': 3776} |
| `processes` | {'int': 3776} |
| `pssFallbackProcesses` | {'int': 3776} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3776} |
| `boundedLogPssKb` | {'int': 3776} |
| `boxNodeOtherPssKb` | {'int': 3776} |
| `cookiePersistPssKb` | {'int': 3776} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3776} |
| `execDaemonWindowProcesses` | {'int': 3776} |
| `execDaemonWindowPssKb` | {'int': 3776} |
| `kind` | {'str': 3776} |
| `playwrightServerPssKb` | {'int': 3776} |
| `playwrightWorkerPssKb` | {'int': 3776} |
| `sandHostPssKb` | {'int': 3776} |
| `sessionSyncPssKb` | {'int': 3776} |
| `supervisorPssKb` | {'int': 3776} |
| `uaGovernorPssKb` | {'int': 3776} |
| `unrecognizedNodeProcesses` | {'int': 3776} |
| `unrecognizedNodePssKb` | {'int': 3776} |
| `webBotAuthPssKb` | {'int': 3776} |
| `windowRouterPssKb` | {'int': 3776} |
| `xfcePanelPssKb` | {'int': 3776} |
| `xvfbPssKb` | {'int': 3776} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3776 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
