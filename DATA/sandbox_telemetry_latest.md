# sandbox_telemetry_parse — 2026-12-16 20:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3986569 lines=8685
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3887 |
| `process_role_sample` | 3887 |
| `store_fuse_start` | 901 |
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
| `chromeBrowserPssKb` | {'int': 3887} |
| `chromeGpuPssKb` | {'int': 3887} |
| `chromeOtherPssKb` | {'int': 3887} |
| `chromeProcesses` | {'int': 3887} |
| `chromeProfiles` | {'int': 3887} |
| `chromeRendererMaxPssKb` | {'int': 3887} |
| `chromeRendererPssKb` | {'int': 3887} |
| `chromeRenderers` | {'int': 3887} |
| `chromeTabs` | {'int': 3887} |
| `chromeTabsProbedProfiles` | {'int': 3887} |
| `chromeUtilityPssKb` | {'int': 3887} |
| `desktopPssKb` | {'int': 3887} |
| `hostPssKb` | {'int': 3887} |
| `kind` | {'str': 3887} |
| `memAvailableKb` | {'int': 3887} |
| `memTotalKb` | {'int': 3887} |
| `otherPssKb` | {'int': 3887} |
| `processes` | {'int': 3887} |
| `pssFallbackProcesses` | {'int': 3887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3887} |
| `boundedLogPssKb` | {'int': 3887} |
| `boxNodeOtherPssKb` | {'int': 3887} |
| `cookiePersistPssKb` | {'int': 3887} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3887} |
| `execDaemonWindowProcesses` | {'int': 3887} |
| `execDaemonWindowPssKb` | {'int': 3887} |
| `kind` | {'str': 3887} |
| `playwrightServerPssKb` | {'int': 3887} |
| `playwrightWorkerPssKb` | {'int': 3887} |
| `sandHostPssKb` | {'int': 3887} |
| `sessionSyncPssKb` | {'int': 3887} |
| `supervisorPssKb` | {'int': 3887} |
| `uaGovernorPssKb` | {'int': 3887} |
| `unrecognizedNodeProcesses` | {'int': 3887} |
| `unrecognizedNodePssKb` | {'int': 3887} |
| `webBotAuthPssKb` | {'int': 3887} |
| `windowRouterPssKb` | {'int': 3887} |
| `xfcePanelPssKb` | {'int': 3887} |
| `xvfbPssKb` | {'int': 3887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 901} |
| `kind` | {'str': 901} |
| `source` | {'str': 901} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
