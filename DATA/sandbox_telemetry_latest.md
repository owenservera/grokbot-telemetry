# sandbox_telemetry_parse — 2026-12-17 18:03:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4990922 lines=10835
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4866 |
| `process_role_sample` | 4866 |
| `store_fuse_start` | 1093 |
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
| `chromeBrowserPssKb` | {'int': 4866} |
| `chromeGpuPssKb` | {'int': 4866} |
| `chromeOtherPssKb` | {'int': 4866} |
| `chromeProcesses` | {'int': 4866} |
| `chromeProfiles` | {'int': 4866} |
| `chromeRendererMaxPssKb` | {'int': 4866} |
| `chromeRendererPssKb` | {'int': 4866} |
| `chromeRenderers` | {'int': 4866} |
| `chromeTabs` | {'int': 4866} |
| `chromeTabsProbedProfiles` | {'int': 4866} |
| `chromeUtilityPssKb` | {'int': 4866} |
| `desktopPssKb` | {'int': 4866} |
| `hostPssKb` | {'int': 4866} |
| `kind` | {'str': 4866} |
| `memAvailableKb` | {'int': 4866} |
| `memTotalKb` | {'int': 4866} |
| `otherPssKb` | {'int': 4866} |
| `processes` | {'int': 4866} |
| `pssFallbackProcesses` | {'int': 4866} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4866} |
| `boundedLogPssKb` | {'int': 4866} |
| `boxNodeOtherPssKb` | {'int': 4866} |
| `cookiePersistPssKb` | {'int': 4866} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4866} |
| `execDaemonWindowProcesses` | {'int': 4866} |
| `execDaemonWindowPssKb` | {'int': 4866} |
| `kind` | {'str': 4866} |
| `playwrightServerPssKb` | {'int': 4866} |
| `playwrightWorkerPssKb` | {'int': 4866} |
| `sandHostPssKb` | {'int': 4866} |
| `sessionSyncPssKb` | {'int': 4866} |
| `supervisorPssKb` | {'int': 4866} |
| `uaGovernorPssKb` | {'int': 4866} |
| `unrecognizedNodeProcesses` | {'int': 4866} |
| `unrecognizedNodePssKb` | {'int': 4866} |
| `webBotAuthPssKb` | {'int': 4866} |
| `windowRouterPssKb` | {'int': 4866} |
| `xfcePanelPssKb` | {'int': 4866} |
| `xvfbPssKb` | {'int': 4866} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1093} |
| `kind` | {'str': 1093} |
| `source` | {'str': 1093} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4866 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
