# sandbox_telemetry_parse — 2026-12-17 05:41:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4414633 lines=9604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4304 |
| `process_role_sample` | 4304 |
| `store_fuse_start` | 986 |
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
| `chromeBrowserPssKb` | {'int': 4304} |
| `chromeGpuPssKb` | {'int': 4304} |
| `chromeOtherPssKb` | {'int': 4304} |
| `chromeProcesses` | {'int': 4304} |
| `chromeProfiles` | {'int': 4304} |
| `chromeRendererMaxPssKb` | {'int': 4304} |
| `chromeRendererPssKb` | {'int': 4304} |
| `chromeRenderers` | {'int': 4304} |
| `chromeTabs` | {'int': 4304} |
| `chromeTabsProbedProfiles` | {'int': 4304} |
| `chromeUtilityPssKb` | {'int': 4304} |
| `desktopPssKb` | {'int': 4304} |
| `hostPssKb` | {'int': 4304} |
| `kind` | {'str': 4304} |
| `memAvailableKb` | {'int': 4304} |
| `memTotalKb` | {'int': 4304} |
| `otherPssKb` | {'int': 4304} |
| `processes` | {'int': 4304} |
| `pssFallbackProcesses` | {'int': 4304} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4304} |
| `boundedLogPssKb` | {'int': 4304} |
| `boxNodeOtherPssKb` | {'int': 4304} |
| `cookiePersistPssKb` | {'int': 4304} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4304} |
| `execDaemonWindowProcesses` | {'int': 4304} |
| `execDaemonWindowPssKb` | {'int': 4304} |
| `kind` | {'str': 4304} |
| `playwrightServerPssKb` | {'int': 4304} |
| `playwrightWorkerPssKb` | {'int': 4304} |
| `sandHostPssKb` | {'int': 4304} |
| `sessionSyncPssKb` | {'int': 4304} |
| `supervisorPssKb` | {'int': 4304} |
| `uaGovernorPssKb` | {'int': 4304} |
| `unrecognizedNodeProcesses` | {'int': 4304} |
| `unrecognizedNodePssKb` | {'int': 4304} |
| `webBotAuthPssKb` | {'int': 4304} |
| `windowRouterPssKb` | {'int': 4304} |
| `xfcePanelPssKb` | {'int': 4304} |
| `xvfbPssKb` | {'int': 4304} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 986} |
| `kind` | {'str': 986} |
| `source` | {'str': 986} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4304 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
