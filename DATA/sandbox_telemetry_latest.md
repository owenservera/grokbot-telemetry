# sandbox_telemetry_parse — 2026-12-15 02:02:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2144960 lines=4713
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2094 |
| `process_role_sample` | 2094 |
| `store_fuse_start` | 517 |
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
| `chromeBrowserPssKb` | {'int': 2094} |
| `chromeGpuPssKb` | {'int': 2094} |
| `chromeOtherPssKb` | {'int': 2094} |
| `chromeProcesses` | {'int': 2094} |
| `chromeProfiles` | {'int': 2094} |
| `chromeRendererMaxPssKb` | {'int': 2094} |
| `chromeRendererPssKb` | {'int': 2094} |
| `chromeRenderers` | {'int': 2094} |
| `chromeTabs` | {'int': 2094} |
| `chromeTabsProbedProfiles` | {'int': 2094} |
| `chromeUtilityPssKb` | {'int': 2094} |
| `desktopPssKb` | {'int': 2094} |
| `hostPssKb` | {'int': 2094} |
| `kind` | {'str': 2094} |
| `memAvailableKb` | {'int': 2094} |
| `memTotalKb` | {'int': 2094} |
| `otherPssKb` | {'int': 2094} |
| `processes` | {'int': 2094} |
| `pssFallbackProcesses` | {'int': 2094} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2094} |
| `boundedLogPssKb` | {'int': 2094} |
| `boxNodeOtherPssKb` | {'int': 2094} |
| `cookiePersistPssKb` | {'int': 2094} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2094} |
| `execDaemonWindowProcesses` | {'int': 2094} |
| `execDaemonWindowPssKb` | {'int': 2094} |
| `kind` | {'str': 2094} |
| `playwrightServerPssKb` | {'int': 2094} |
| `playwrightWorkerPssKb` | {'int': 2094} |
| `sandHostPssKb` | {'int': 2094} |
| `sessionSyncPssKb` | {'int': 2094} |
| `supervisorPssKb` | {'int': 2094} |
| `uaGovernorPssKb` | {'int': 2094} |
| `unrecognizedNodeProcesses` | {'int': 2094} |
| `unrecognizedNodePssKb` | {'int': 2094} |
| `webBotAuthPssKb` | {'int': 2094} |
| `windowRouterPssKb` | {'int': 2094} |
| `xfcePanelPssKb` | {'int': 2094} |
| `xvfbPssKb` | {'int': 2094} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 517} |
| `kind` | {'str': 517} |
| `source` | {'str': 517} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2094 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
