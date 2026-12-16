# sandbox_telemetry_parse — 2026-12-17 00:04:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4159875 lines=9055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4056 |
| `process_role_sample` | 4056 |
| `store_fuse_start` | 933 |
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
| `chromeBrowserPssKb` | {'int': 4056} |
| `chromeGpuPssKb` | {'int': 4056} |
| `chromeOtherPssKb` | {'int': 4056} |
| `chromeProcesses` | {'int': 4056} |
| `chromeProfiles` | {'int': 4056} |
| `chromeRendererMaxPssKb` | {'int': 4056} |
| `chromeRendererPssKb` | {'int': 4056} |
| `chromeRenderers` | {'int': 4056} |
| `chromeTabs` | {'int': 4056} |
| `chromeTabsProbedProfiles` | {'int': 4056} |
| `chromeUtilityPssKb` | {'int': 4056} |
| `desktopPssKb` | {'int': 4056} |
| `hostPssKb` | {'int': 4056} |
| `kind` | {'str': 4056} |
| `memAvailableKb` | {'int': 4056} |
| `memTotalKb` | {'int': 4056} |
| `otherPssKb` | {'int': 4056} |
| `processes` | {'int': 4056} |
| `pssFallbackProcesses` | {'int': 4056} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4056} |
| `boundedLogPssKb` | {'int': 4056} |
| `boxNodeOtherPssKb` | {'int': 4056} |
| `cookiePersistPssKb` | {'int': 4056} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4056} |
| `execDaemonWindowProcesses` | {'int': 4056} |
| `execDaemonWindowPssKb` | {'int': 4056} |
| `kind` | {'str': 4056} |
| `playwrightServerPssKb` | {'int': 4056} |
| `playwrightWorkerPssKb` | {'int': 4056} |
| `sandHostPssKb` | {'int': 4056} |
| `sessionSyncPssKb` | {'int': 4056} |
| `supervisorPssKb` | {'int': 4056} |
| `uaGovernorPssKb` | {'int': 4056} |
| `unrecognizedNodeProcesses` | {'int': 4056} |
| `unrecognizedNodePssKb` | {'int': 4056} |
| `webBotAuthPssKb` | {'int': 4056} |
| `windowRouterPssKb` | {'int': 4056} |
| `xfcePanelPssKb` | {'int': 4056} |
| `xvfbPssKb` | {'int': 4056} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 933} |
| `kind` | {'str': 933} |
| `source` | {'str': 933} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4056 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
