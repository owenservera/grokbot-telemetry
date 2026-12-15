# sandbox_telemetry_parse — 2026-12-15 07:12:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2360879 lines=5183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2304 |
| `process_role_sample` | 2304 |
| `store_fuse_start` | 567 |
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
| `chromeBrowserPssKb` | {'int': 2304} |
| `chromeGpuPssKb` | {'int': 2304} |
| `chromeOtherPssKb` | {'int': 2304} |
| `chromeProcesses` | {'int': 2304} |
| `chromeProfiles` | {'int': 2304} |
| `chromeRendererMaxPssKb` | {'int': 2304} |
| `chromeRendererPssKb` | {'int': 2304} |
| `chromeRenderers` | {'int': 2304} |
| `chromeTabs` | {'int': 2304} |
| `chromeTabsProbedProfiles` | {'int': 2304} |
| `chromeUtilityPssKb` | {'int': 2304} |
| `desktopPssKb` | {'int': 2304} |
| `hostPssKb` | {'int': 2304} |
| `kind` | {'str': 2304} |
| `memAvailableKb` | {'int': 2304} |
| `memTotalKb` | {'int': 2304} |
| `otherPssKb` | {'int': 2304} |
| `processes` | {'int': 2304} |
| `pssFallbackProcesses` | {'int': 2304} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2304} |
| `boundedLogPssKb` | {'int': 2304} |
| `boxNodeOtherPssKb` | {'int': 2304} |
| `cookiePersistPssKb` | {'int': 2304} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2304} |
| `execDaemonWindowProcesses` | {'int': 2304} |
| `execDaemonWindowPssKb` | {'int': 2304} |
| `kind` | {'str': 2304} |
| `playwrightServerPssKb` | {'int': 2304} |
| `playwrightWorkerPssKb` | {'int': 2304} |
| `sandHostPssKb` | {'int': 2304} |
| `sessionSyncPssKb` | {'int': 2304} |
| `supervisorPssKb` | {'int': 2304} |
| `uaGovernorPssKb` | {'int': 2304} |
| `unrecognizedNodeProcesses` | {'int': 2304} |
| `unrecognizedNodePssKb` | {'int': 2304} |
| `webBotAuthPssKb` | {'int': 2304} |
| `windowRouterPssKb` | {'int': 2304} |
| `xfcePanelPssKb` | {'int': 2304} |
| `xvfbPssKb` | {'int': 2304} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2304 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
