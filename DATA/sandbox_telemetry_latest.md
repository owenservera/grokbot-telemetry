# sandbox_telemetry_parse — 2026-12-14 20:26:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1899138 lines=4188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1854 |
| `process_role_sample` | 1854 |
| `store_fuse_start` | 472 |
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
| `chromeBrowserPssKb` | {'int': 1854} |
| `chromeGpuPssKb` | {'int': 1854} |
| `chromeOtherPssKb` | {'int': 1854} |
| `chromeProcesses` | {'int': 1854} |
| `chromeProfiles` | {'int': 1854} |
| `chromeRendererMaxPssKb` | {'int': 1854} |
| `chromeRendererPssKb` | {'int': 1854} |
| `chromeRenderers` | {'int': 1854} |
| `chromeTabs` | {'int': 1854} |
| `chromeTabsProbedProfiles` | {'int': 1854} |
| `chromeUtilityPssKb` | {'int': 1854} |
| `desktopPssKb` | {'int': 1854} |
| `hostPssKb` | {'int': 1854} |
| `kind` | {'str': 1854} |
| `memAvailableKb` | {'int': 1854} |
| `memTotalKb` | {'int': 1854} |
| `otherPssKb` | {'int': 1854} |
| `processes` | {'int': 1854} |
| `pssFallbackProcesses` | {'int': 1854} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1854} |
| `boundedLogPssKb` | {'int': 1854} |
| `boxNodeOtherPssKb` | {'int': 1854} |
| `cookiePersistPssKb` | {'int': 1854} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1854} |
| `execDaemonWindowProcesses` | {'int': 1854} |
| `execDaemonWindowPssKb` | {'int': 1854} |
| `kind` | {'str': 1854} |
| `playwrightServerPssKb` | {'int': 1854} |
| `playwrightWorkerPssKb` | {'int': 1854} |
| `sandHostPssKb` | {'int': 1854} |
| `sessionSyncPssKb` | {'int': 1854} |
| `supervisorPssKb` | {'int': 1854} |
| `uaGovernorPssKb` | {'int': 1854} |
| `unrecognizedNodeProcesses` | {'int': 1854} |
| `unrecognizedNodePssKb` | {'int': 1854} |
| `webBotAuthPssKb` | {'int': 1854} |
| `windowRouterPssKb` | {'int': 1854} |
| `xfcePanelPssKb` | {'int': 1854} |
| `xvfbPssKb` | {'int': 1854} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1854 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
