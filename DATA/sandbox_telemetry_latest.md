# sandbox_telemetry_parse — 2026-12-15 21:26:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2981713 lines=6530
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2908 |
| `process_role_sample` | 2908 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 2908} |
| `chromeGpuPssKb` | {'int': 2908} |
| `chromeOtherPssKb` | {'int': 2908} |
| `chromeProcesses` | {'int': 2908} |
| `chromeProfiles` | {'int': 2908} |
| `chromeRendererMaxPssKb` | {'int': 2908} |
| `chromeRendererPssKb` | {'int': 2908} |
| `chromeRenderers` | {'int': 2908} |
| `chromeTabs` | {'int': 2908} |
| `chromeTabsProbedProfiles` | {'int': 2908} |
| `chromeUtilityPssKb` | {'int': 2908} |
| `desktopPssKb` | {'int': 2908} |
| `hostPssKb` | {'int': 2908} |
| `kind` | {'str': 2908} |
| `memAvailableKb` | {'int': 2908} |
| `memTotalKb` | {'int': 2908} |
| `otherPssKb` | {'int': 2908} |
| `processes` | {'int': 2908} |
| `pssFallbackProcesses` | {'int': 2908} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2908} |
| `boundedLogPssKb` | {'int': 2908} |
| `boxNodeOtherPssKb` | {'int': 2908} |
| `cookiePersistPssKb` | {'int': 2908} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2908} |
| `execDaemonWindowProcesses` | {'int': 2908} |
| `execDaemonWindowPssKb` | {'int': 2908} |
| `kind` | {'str': 2908} |
| `playwrightServerPssKb` | {'int': 2908} |
| `playwrightWorkerPssKb` | {'int': 2908} |
| `sandHostPssKb` | {'int': 2908} |
| `sessionSyncPssKb` | {'int': 2908} |
| `supervisorPssKb` | {'int': 2908} |
| `uaGovernorPssKb` | {'int': 2908} |
| `unrecognizedNodeProcesses` | {'int': 2908} |
| `unrecognizedNodePssKb` | {'int': 2908} |
| `webBotAuthPssKb` | {'int': 2908} |
| `windowRouterPssKb` | {'int': 2908} |
| `xfcePanelPssKb` | {'int': 2908} |
| `xvfbPssKb` | {'int': 2908} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2908 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
