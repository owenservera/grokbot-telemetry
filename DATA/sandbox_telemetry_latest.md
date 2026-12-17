# sandbox_telemetry_parse — 2026-12-17 18:14:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4999152 lines=10853
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4874 |
| `process_role_sample` | 4874 |
| `store_fuse_start` | 1095 |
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
| `chromeBrowserPssKb` | {'int': 4874} |
| `chromeGpuPssKb` | {'int': 4874} |
| `chromeOtherPssKb` | {'int': 4874} |
| `chromeProcesses` | {'int': 4874} |
| `chromeProfiles` | {'int': 4874} |
| `chromeRendererMaxPssKb` | {'int': 4874} |
| `chromeRendererPssKb` | {'int': 4874} |
| `chromeRenderers` | {'int': 4874} |
| `chromeTabs` | {'int': 4874} |
| `chromeTabsProbedProfiles` | {'int': 4874} |
| `chromeUtilityPssKb` | {'int': 4874} |
| `desktopPssKb` | {'int': 4874} |
| `hostPssKb` | {'int': 4874} |
| `kind` | {'str': 4874} |
| `memAvailableKb` | {'int': 4874} |
| `memTotalKb` | {'int': 4874} |
| `otherPssKb` | {'int': 4874} |
| `processes` | {'int': 4874} |
| `pssFallbackProcesses` | {'int': 4874} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4874} |
| `boundedLogPssKb` | {'int': 4874} |
| `boxNodeOtherPssKb` | {'int': 4874} |
| `cookiePersistPssKb` | {'int': 4874} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4874} |
| `execDaemonWindowProcesses` | {'int': 4874} |
| `execDaemonWindowPssKb` | {'int': 4874} |
| `kind` | {'str': 4874} |
| `playwrightServerPssKb` | {'int': 4874} |
| `playwrightWorkerPssKb` | {'int': 4874} |
| `sandHostPssKb` | {'int': 4874} |
| `sessionSyncPssKb` | {'int': 4874} |
| `supervisorPssKb` | {'int': 4874} |
| `uaGovernorPssKb` | {'int': 4874} |
| `unrecognizedNodeProcesses` | {'int': 4874} |
| `unrecognizedNodePssKb` | {'int': 4874} |
| `webBotAuthPssKb` | {'int': 4874} |
| `windowRouterPssKb` | {'int': 4874} |
| `xfcePanelPssKb` | {'int': 4874} |
| `xvfbPssKb` | {'int': 4874} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1095} |
| `kind` | {'str': 1095} |
| `source` | {'str': 1095} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4874 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
