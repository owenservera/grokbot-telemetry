# sandbox_telemetry_parse — 2026-12-19 01:01:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6312342 lines=13700
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6157 |
| `process_role_sample` | 6157 |
| `store_fuse_start` | 1376 |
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
| `chromeBrowserPssKb` | {'int': 6157} |
| `chromeGpuPssKb` | {'int': 6157} |
| `chromeOtherPssKb` | {'int': 6157} |
| `chromeProcesses` | {'int': 6157} |
| `chromeProfiles` | {'int': 6157} |
| `chromeRendererMaxPssKb` | {'int': 6157} |
| `chromeRendererPssKb` | {'int': 6157} |
| `chromeRenderers` | {'int': 6157} |
| `chromeTabs` | {'int': 6157} |
| `chromeTabsProbedProfiles` | {'int': 6157} |
| `chromeUtilityPssKb` | {'int': 6157} |
| `desktopPssKb` | {'int': 6157} |
| `hostPssKb` | {'int': 6157} |
| `kind` | {'str': 6157} |
| `memAvailableKb` | {'int': 6157} |
| `memTotalKb` | {'int': 6157} |
| `otherPssKb` | {'int': 6157} |
| `processes` | {'int': 6157} |
| `pssFallbackProcesses` | {'int': 6157} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6157} |
| `boundedLogPssKb` | {'int': 6157} |
| `boxNodeOtherPssKb` | {'int': 6157} |
| `cookiePersistPssKb` | {'int': 6157} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6157} |
| `execDaemonWindowProcesses` | {'int': 6157} |
| `execDaemonWindowPssKb` | {'int': 6157} |
| `kind` | {'str': 6157} |
| `playwrightServerPssKb` | {'int': 6157} |
| `playwrightWorkerPssKb` | {'int': 6157} |
| `sandHostPssKb` | {'int': 6157} |
| `sessionSyncPssKb` | {'int': 6157} |
| `supervisorPssKb` | {'int': 6157} |
| `uaGovernorPssKb` | {'int': 6157} |
| `unrecognizedNodeProcesses` | {'int': 6157} |
| `unrecognizedNodePssKb` | {'int': 6157} |
| `webBotAuthPssKb` | {'int': 6157} |
| `windowRouterPssKb` | {'int': 6157} |
| `xfcePanelPssKb` | {'int': 6157} |
| `xvfbPssKb` | {'int': 6157} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1376} |
| `kind` | {'str': 1376} |
| `source` | {'str': 1376} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6157 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
