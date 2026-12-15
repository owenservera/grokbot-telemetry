# sandbox_telemetry_parse — 2026-12-15 20:37:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2938012 lines=6441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2865 |
| `process_role_sample` | 2865 |
| `store_fuse_start` | 701 |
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
| `chromeBrowserPssKb` | {'int': 2865} |
| `chromeGpuPssKb` | {'int': 2865} |
| `chromeOtherPssKb` | {'int': 2865} |
| `chromeProcesses` | {'int': 2865} |
| `chromeProfiles` | {'int': 2865} |
| `chromeRendererMaxPssKb` | {'int': 2865} |
| `chromeRendererPssKb` | {'int': 2865} |
| `chromeRenderers` | {'int': 2865} |
| `chromeTabs` | {'int': 2865} |
| `chromeTabsProbedProfiles` | {'int': 2865} |
| `chromeUtilityPssKb` | {'int': 2865} |
| `desktopPssKb` | {'int': 2865} |
| `hostPssKb` | {'int': 2865} |
| `kind` | {'str': 2865} |
| `memAvailableKb` | {'int': 2865} |
| `memTotalKb` | {'int': 2865} |
| `otherPssKb` | {'int': 2865} |
| `processes` | {'int': 2865} |
| `pssFallbackProcesses` | {'int': 2865} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2865} |
| `boundedLogPssKb` | {'int': 2865} |
| `boxNodeOtherPssKb` | {'int': 2865} |
| `cookiePersistPssKb` | {'int': 2865} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2865} |
| `execDaemonWindowProcesses` | {'int': 2865} |
| `execDaemonWindowPssKb` | {'int': 2865} |
| `kind` | {'str': 2865} |
| `playwrightServerPssKb` | {'int': 2865} |
| `playwrightWorkerPssKb` | {'int': 2865} |
| `sandHostPssKb` | {'int': 2865} |
| `sessionSyncPssKb` | {'int': 2865} |
| `supervisorPssKb` | {'int': 2865} |
| `uaGovernorPssKb` | {'int': 2865} |
| `unrecognizedNodeProcesses` | {'int': 2865} |
| `unrecognizedNodePssKb` | {'int': 2865} |
| `webBotAuthPssKb` | {'int': 2865} |
| `windowRouterPssKb` | {'int': 2865} |
| `xfcePanelPssKb` | {'int': 2865} |
| `xvfbPssKb` | {'int': 2865} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 701} |
| `kind` | {'str': 701} |
| `source` | {'str': 701} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2865 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
