# sandbox_telemetry_parse — 2026-12-18 04:16:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5439904 lines=11803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5304 |
| `process_role_sample` | 5304 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5304} |
| `chromeGpuPssKb` | {'int': 5304} |
| `chromeOtherPssKb` | {'int': 5304} |
| `chromeProcesses` | {'int': 5304} |
| `chromeProfiles` | {'int': 5304} |
| `chromeRendererMaxPssKb` | {'int': 5304} |
| `chromeRendererPssKb` | {'int': 5304} |
| `chromeRenderers` | {'int': 5304} |
| `chromeTabs` | {'int': 5304} |
| `chromeTabsProbedProfiles` | {'int': 5304} |
| `chromeUtilityPssKb` | {'int': 5304} |
| `desktopPssKb` | {'int': 5304} |
| `hostPssKb` | {'int': 5304} |
| `kind` | {'str': 5304} |
| `memAvailableKb` | {'int': 5304} |
| `memTotalKb` | {'int': 5304} |
| `otherPssKb` | {'int': 5304} |
| `processes` | {'int': 5304} |
| `pssFallbackProcesses` | {'int': 5304} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5304} |
| `boundedLogPssKb` | {'int': 5304} |
| `boxNodeOtherPssKb` | {'int': 5304} |
| `cookiePersistPssKb` | {'int': 5304} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5304} |
| `execDaemonWindowProcesses` | {'int': 5304} |
| `execDaemonWindowPssKb` | {'int': 5304} |
| `kind` | {'str': 5304} |
| `playwrightServerPssKb` | {'int': 5304} |
| `playwrightWorkerPssKb` | {'int': 5304} |
| `sandHostPssKb` | {'int': 5304} |
| `sessionSyncPssKb` | {'int': 5304} |
| `supervisorPssKb` | {'int': 5304} |
| `uaGovernorPssKb` | {'int': 5304} |
| `unrecognizedNodeProcesses` | {'int': 5304} |
| `unrecognizedNodePssKb` | {'int': 5304} |
| `webBotAuthPssKb` | {'int': 5304} |
| `windowRouterPssKb` | {'int': 5304} |
| `xfcePanelPssKb` | {'int': 5304} |
| `xvfbPssKb` | {'int': 5304} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5304 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
