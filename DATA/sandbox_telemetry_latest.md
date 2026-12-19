# sandbox_telemetry_parse — 2026-12-19 04:11:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6452005 lines=13999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6294 |
| `process_role_sample` | 6294 |
| `store_fuse_start` | 1401 |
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
| `chromeBrowserPssKb` | {'int': 6294} |
| `chromeGpuPssKb` | {'int': 6294} |
| `chromeOtherPssKb` | {'int': 6294} |
| `chromeProcesses` | {'int': 6294} |
| `chromeProfiles` | {'int': 6294} |
| `chromeRendererMaxPssKb` | {'int': 6294} |
| `chromeRendererPssKb` | {'int': 6294} |
| `chromeRenderers` | {'int': 6294} |
| `chromeTabs` | {'int': 6294} |
| `chromeTabsProbedProfiles` | {'int': 6294} |
| `chromeUtilityPssKb` | {'int': 6294} |
| `desktopPssKb` | {'int': 6294} |
| `hostPssKb` | {'int': 6294} |
| `kind` | {'str': 6294} |
| `memAvailableKb` | {'int': 6294} |
| `memTotalKb` | {'int': 6294} |
| `otherPssKb` | {'int': 6294} |
| `processes` | {'int': 6294} |
| `pssFallbackProcesses` | {'int': 6294} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6294} |
| `boundedLogPssKb` | {'int': 6294} |
| `boxNodeOtherPssKb` | {'int': 6294} |
| `cookiePersistPssKb` | {'int': 6294} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6294} |
| `execDaemonWindowProcesses` | {'int': 6294} |
| `execDaemonWindowPssKb` | {'int': 6294} |
| `kind` | {'str': 6294} |
| `playwrightServerPssKb` | {'int': 6294} |
| `playwrightWorkerPssKb` | {'int': 6294} |
| `sandHostPssKb` | {'int': 6294} |
| `sessionSyncPssKb` | {'int': 6294} |
| `supervisorPssKb` | {'int': 6294} |
| `uaGovernorPssKb` | {'int': 6294} |
| `unrecognizedNodeProcesses` | {'int': 6294} |
| `unrecognizedNodePssKb` | {'int': 6294} |
| `webBotAuthPssKb` | {'int': 6294} |
| `windowRouterPssKb` | {'int': 6294} |
| `xfcePanelPssKb` | {'int': 6294} |
| `xvfbPssKb` | {'int': 6294} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1401} |
| `kind` | {'str': 1401} |
| `source` | {'str': 1401} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6294 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
