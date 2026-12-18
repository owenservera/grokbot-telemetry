# sandbox_telemetry_parse — 2026-12-18 14:24:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5870193 lines=12735
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5725 |
| `process_role_sample` | 5725 |
| `store_fuse_start` | 1275 |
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
| `chromeBrowserPssKb` | {'int': 5725} |
| `chromeGpuPssKb` | {'int': 5725} |
| `chromeOtherPssKb` | {'int': 5725} |
| `chromeProcesses` | {'int': 5725} |
| `chromeProfiles` | {'int': 5725} |
| `chromeRendererMaxPssKb` | {'int': 5725} |
| `chromeRendererPssKb` | {'int': 5725} |
| `chromeRenderers` | {'int': 5725} |
| `chromeTabs` | {'int': 5725} |
| `chromeTabsProbedProfiles` | {'int': 5725} |
| `chromeUtilityPssKb` | {'int': 5725} |
| `desktopPssKb` | {'int': 5725} |
| `hostPssKb` | {'int': 5725} |
| `kind` | {'str': 5725} |
| `memAvailableKb` | {'int': 5725} |
| `memTotalKb` | {'int': 5725} |
| `otherPssKb` | {'int': 5725} |
| `processes` | {'int': 5725} |
| `pssFallbackProcesses` | {'int': 5725} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5725} |
| `boundedLogPssKb` | {'int': 5725} |
| `boxNodeOtherPssKb` | {'int': 5725} |
| `cookiePersistPssKb` | {'int': 5725} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5725} |
| `execDaemonWindowProcesses` | {'int': 5725} |
| `execDaemonWindowPssKb` | {'int': 5725} |
| `kind` | {'str': 5725} |
| `playwrightServerPssKb` | {'int': 5725} |
| `playwrightWorkerPssKb` | {'int': 5725} |
| `sandHostPssKb` | {'int': 5725} |
| `sessionSyncPssKb` | {'int': 5725} |
| `supervisorPssKb` | {'int': 5725} |
| `uaGovernorPssKb` | {'int': 5725} |
| `unrecognizedNodeProcesses` | {'int': 5725} |
| `unrecognizedNodePssKb` | {'int': 5725} |
| `webBotAuthPssKb` | {'int': 5725} |
| `windowRouterPssKb` | {'int': 5725} |
| `xfcePanelPssKb` | {'int': 5725} |
| `xvfbPssKb` | {'int': 5725} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1275} |
| `kind` | {'str': 1275} |
| `source` | {'str': 1275} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5725 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
