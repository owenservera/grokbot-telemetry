# sandbox_telemetry_parse — 2026-12-19 03:53:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6443736 lines=13980
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6286 |
| `process_role_sample` | 6286 |
| `store_fuse_start` | 1398 |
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
| `chromeBrowserPssKb` | {'int': 6286} |
| `chromeGpuPssKb` | {'int': 6286} |
| `chromeOtherPssKb` | {'int': 6286} |
| `chromeProcesses` | {'int': 6286} |
| `chromeProfiles` | {'int': 6286} |
| `chromeRendererMaxPssKb` | {'int': 6286} |
| `chromeRendererPssKb` | {'int': 6286} |
| `chromeRenderers` | {'int': 6286} |
| `chromeTabs` | {'int': 6286} |
| `chromeTabsProbedProfiles` | {'int': 6286} |
| `chromeUtilityPssKb` | {'int': 6286} |
| `desktopPssKb` | {'int': 6286} |
| `hostPssKb` | {'int': 6286} |
| `kind` | {'str': 6286} |
| `memAvailableKb` | {'int': 6286} |
| `memTotalKb` | {'int': 6286} |
| `otherPssKb` | {'int': 6286} |
| `processes` | {'int': 6286} |
| `pssFallbackProcesses` | {'int': 6286} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6286} |
| `boundedLogPssKb` | {'int': 6286} |
| `boxNodeOtherPssKb` | {'int': 6286} |
| `cookiePersistPssKb` | {'int': 6286} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6286} |
| `execDaemonWindowProcesses` | {'int': 6286} |
| `execDaemonWindowPssKb` | {'int': 6286} |
| `kind` | {'str': 6286} |
| `playwrightServerPssKb` | {'int': 6286} |
| `playwrightWorkerPssKb` | {'int': 6286} |
| `sandHostPssKb` | {'int': 6286} |
| `sessionSyncPssKb` | {'int': 6286} |
| `supervisorPssKb` | {'int': 6286} |
| `uaGovernorPssKb` | {'int': 6286} |
| `unrecognizedNodeProcesses` | {'int': 6286} |
| `unrecognizedNodePssKb` | {'int': 6286} |
| `webBotAuthPssKb` | {'int': 6286} |
| `windowRouterPssKb` | {'int': 6286} |
| `xfcePanelPssKb` | {'int': 6286} |
| `xvfbPssKb` | {'int': 6286} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1398} |
| `kind` | {'str': 1398} |
| `source` | {'str': 1398} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6286 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
