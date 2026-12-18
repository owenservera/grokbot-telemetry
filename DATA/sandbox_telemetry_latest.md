# sandbox_telemetry_parse — 2026-12-18 16:33:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5957097 lines=12924
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5810 |
| `process_role_sample` | 5810 |
| `store_fuse_start` | 1294 |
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
| `chromeBrowserPssKb` | {'int': 5810} |
| `chromeGpuPssKb` | {'int': 5810} |
| `chromeOtherPssKb` | {'int': 5810} |
| `chromeProcesses` | {'int': 5810} |
| `chromeProfiles` | {'int': 5810} |
| `chromeRendererMaxPssKb` | {'int': 5810} |
| `chromeRendererPssKb` | {'int': 5810} |
| `chromeRenderers` | {'int': 5810} |
| `chromeTabs` | {'int': 5810} |
| `chromeTabsProbedProfiles` | {'int': 5810} |
| `chromeUtilityPssKb` | {'int': 5810} |
| `desktopPssKb` | {'int': 5810} |
| `hostPssKb` | {'int': 5810} |
| `kind` | {'str': 5810} |
| `memAvailableKb` | {'int': 5810} |
| `memTotalKb` | {'int': 5810} |
| `otherPssKb` | {'int': 5810} |
| `processes` | {'int': 5810} |
| `pssFallbackProcesses` | {'int': 5810} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5810} |
| `boundedLogPssKb` | {'int': 5810} |
| `boxNodeOtherPssKb` | {'int': 5810} |
| `cookiePersistPssKb` | {'int': 5810} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5810} |
| `execDaemonWindowProcesses` | {'int': 5810} |
| `execDaemonWindowPssKb` | {'int': 5810} |
| `kind` | {'str': 5810} |
| `playwrightServerPssKb` | {'int': 5810} |
| `playwrightWorkerPssKb` | {'int': 5810} |
| `sandHostPssKb` | {'int': 5810} |
| `sessionSyncPssKb` | {'int': 5810} |
| `supervisorPssKb` | {'int': 5810} |
| `uaGovernorPssKb` | {'int': 5810} |
| `unrecognizedNodeProcesses` | {'int': 5810} |
| `unrecognizedNodePssKb` | {'int': 5810} |
| `webBotAuthPssKb` | {'int': 5810} |
| `windowRouterPssKb` | {'int': 5810} |
| `xfcePanelPssKb` | {'int': 5810} |
| `xvfbPssKb` | {'int': 5810} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1294} |
| `kind` | {'str': 1294} |
| `source` | {'str': 1294} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5810 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
