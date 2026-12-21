# sandbox_telemetry_parse — 2026-12-21 21:43:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6944332 lines=15056
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6776 |
| `process_role_sample` | 6776 |
| `store_fuse_start` | 1492 |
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
| `chromeBrowserPssKb` | {'int': 6776} |
| `chromeGpuPssKb` | {'int': 6776} |
| `chromeOtherPssKb` | {'int': 6776} |
| `chromeProcesses` | {'int': 6776} |
| `chromeProfiles` | {'int': 6776} |
| `chromeRendererMaxPssKb` | {'int': 6776} |
| `chromeRendererPssKb` | {'int': 6776} |
| `chromeRenderers` | {'int': 6776} |
| `chromeTabs` | {'int': 6776} |
| `chromeTabsProbedProfiles` | {'int': 6776} |
| `chromeUtilityPssKb` | {'int': 6776} |
| `desktopPssKb` | {'int': 6776} |
| `hostPssKb` | {'int': 6776} |
| `kind` | {'str': 6776} |
| `memAvailableKb` | {'int': 6776} |
| `memTotalKb` | {'int': 6776} |
| `otherPssKb` | {'int': 6776} |
| `processes` | {'int': 6776} |
| `pssFallbackProcesses` | {'int': 6776} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6776} |
| `boundedLogPssKb` | {'int': 6776} |
| `boxNodeOtherPssKb` | {'int': 6776} |
| `cookiePersistPssKb` | {'int': 6776} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6776} |
| `execDaemonWindowProcesses` | {'int': 6776} |
| `execDaemonWindowPssKb` | {'int': 6776} |
| `kind` | {'str': 6776} |
| `playwrightServerPssKb` | {'int': 6776} |
| `playwrightWorkerPssKb` | {'int': 6776} |
| `sandHostPssKb` | {'int': 6776} |
| `sessionSyncPssKb` | {'int': 6776} |
| `supervisorPssKb` | {'int': 6776} |
| `uaGovernorPssKb` | {'int': 6776} |
| `unrecognizedNodeProcesses` | {'int': 6776} |
| `unrecognizedNodePssKb` | {'int': 6776} |
| `webBotAuthPssKb` | {'int': 6776} |
| `windowRouterPssKb` | {'int': 6776} |
| `xfcePanelPssKb` | {'int': 6776} |
| `xvfbPssKb` | {'int': 6776} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1492} |
| `kind` | {'str': 1492} |
| `source` | {'str': 1492} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6776 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
