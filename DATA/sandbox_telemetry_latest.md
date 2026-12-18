# sandbox_telemetry_parse — 2026-12-18 19:34:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6083393 lines=13203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5933 |
| `process_role_sample` | 5933 |
| `store_fuse_start` | 1327 |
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
| `chromeBrowserPssKb` | {'int': 5933} |
| `chromeGpuPssKb` | {'int': 5933} |
| `chromeOtherPssKb` | {'int': 5933} |
| `chromeProcesses` | {'int': 5933} |
| `chromeProfiles` | {'int': 5933} |
| `chromeRendererMaxPssKb` | {'int': 5933} |
| `chromeRendererPssKb` | {'int': 5933} |
| `chromeRenderers` | {'int': 5933} |
| `chromeTabs` | {'int': 5933} |
| `chromeTabsProbedProfiles` | {'int': 5933} |
| `chromeUtilityPssKb` | {'int': 5933} |
| `desktopPssKb` | {'int': 5933} |
| `hostPssKb` | {'int': 5933} |
| `kind` | {'str': 5933} |
| `memAvailableKb` | {'int': 5933} |
| `memTotalKb` | {'int': 5933} |
| `otherPssKb` | {'int': 5933} |
| `processes` | {'int': 5933} |
| `pssFallbackProcesses` | {'int': 5933} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5933} |
| `boundedLogPssKb` | {'int': 5933} |
| `boxNodeOtherPssKb` | {'int': 5933} |
| `cookiePersistPssKb` | {'int': 5933} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5933} |
| `execDaemonWindowProcesses` | {'int': 5933} |
| `execDaemonWindowPssKb` | {'int': 5933} |
| `kind` | {'str': 5933} |
| `playwrightServerPssKb` | {'int': 5933} |
| `playwrightWorkerPssKb` | {'int': 5933} |
| `sandHostPssKb` | {'int': 5933} |
| `sessionSyncPssKb` | {'int': 5933} |
| `supervisorPssKb` | {'int': 5933} |
| `uaGovernorPssKb` | {'int': 5933} |
| `unrecognizedNodeProcesses` | {'int': 5933} |
| `unrecognizedNodePssKb` | {'int': 5933} |
| `webBotAuthPssKb` | {'int': 5933} |
| `windowRouterPssKb` | {'int': 5933} |
| `xfcePanelPssKb` | {'int': 5933} |
| `xvfbPssKb` | {'int': 5933} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1327} |
| `kind` | {'str': 1327} |
| `source` | {'str': 1327} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5933 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
