# sandbox_telemetry_parse — 2026-12-17 18:17:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5002182 lines=10859
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4877 |
| `process_role_sample` | 4877 |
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
| `chromeBrowserPssKb` | {'int': 4877} |
| `chromeGpuPssKb` | {'int': 4877} |
| `chromeOtherPssKb` | {'int': 4877} |
| `chromeProcesses` | {'int': 4877} |
| `chromeProfiles` | {'int': 4877} |
| `chromeRendererMaxPssKb` | {'int': 4877} |
| `chromeRendererPssKb` | {'int': 4877} |
| `chromeRenderers` | {'int': 4877} |
| `chromeTabs` | {'int': 4877} |
| `chromeTabsProbedProfiles` | {'int': 4877} |
| `chromeUtilityPssKb` | {'int': 4877} |
| `desktopPssKb` | {'int': 4877} |
| `hostPssKb` | {'int': 4877} |
| `kind` | {'str': 4877} |
| `memAvailableKb` | {'int': 4877} |
| `memTotalKb` | {'int': 4877} |
| `otherPssKb` | {'int': 4877} |
| `processes` | {'int': 4877} |
| `pssFallbackProcesses` | {'int': 4877} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4877} |
| `boundedLogPssKb` | {'int': 4877} |
| `boxNodeOtherPssKb` | {'int': 4877} |
| `cookiePersistPssKb` | {'int': 4877} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4877} |
| `execDaemonWindowProcesses` | {'int': 4877} |
| `execDaemonWindowPssKb` | {'int': 4877} |
| `kind` | {'str': 4877} |
| `playwrightServerPssKb` | {'int': 4877} |
| `playwrightWorkerPssKb` | {'int': 4877} |
| `sandHostPssKb` | {'int': 4877} |
| `sessionSyncPssKb` | {'int': 4877} |
| `supervisorPssKb` | {'int': 4877} |
| `uaGovernorPssKb` | {'int': 4877} |
| `unrecognizedNodeProcesses` | {'int': 4877} |
| `unrecognizedNodePssKb` | {'int': 4877} |
| `webBotAuthPssKb` | {'int': 4877} |
| `windowRouterPssKb` | {'int': 4877} |
| `xfcePanelPssKb` | {'int': 4877} |
| `xvfbPssKb` | {'int': 4877} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1095} |
| `kind` | {'str': 1095} |
| `source` | {'str': 1095} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4877 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
