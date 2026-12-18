# sandbox_telemetry_parse — 2026-12-19 00:51:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6306159 lines=13686
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6151 |
| `process_role_sample` | 6151 |
| `store_fuse_start` | 1374 |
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
| `chromeBrowserPssKb` | {'int': 6151} |
| `chromeGpuPssKb` | {'int': 6151} |
| `chromeOtherPssKb` | {'int': 6151} |
| `chromeProcesses` | {'int': 6151} |
| `chromeProfiles` | {'int': 6151} |
| `chromeRendererMaxPssKb` | {'int': 6151} |
| `chromeRendererPssKb` | {'int': 6151} |
| `chromeRenderers` | {'int': 6151} |
| `chromeTabs` | {'int': 6151} |
| `chromeTabsProbedProfiles` | {'int': 6151} |
| `chromeUtilityPssKb` | {'int': 6151} |
| `desktopPssKb` | {'int': 6151} |
| `hostPssKb` | {'int': 6151} |
| `kind` | {'str': 6151} |
| `memAvailableKb` | {'int': 6151} |
| `memTotalKb` | {'int': 6151} |
| `otherPssKb` | {'int': 6151} |
| `processes` | {'int': 6151} |
| `pssFallbackProcesses` | {'int': 6151} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6151} |
| `boundedLogPssKb` | {'int': 6151} |
| `boxNodeOtherPssKb` | {'int': 6151} |
| `cookiePersistPssKb` | {'int': 6151} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6151} |
| `execDaemonWindowProcesses` | {'int': 6151} |
| `execDaemonWindowPssKb` | {'int': 6151} |
| `kind` | {'str': 6151} |
| `playwrightServerPssKb` | {'int': 6151} |
| `playwrightWorkerPssKb` | {'int': 6151} |
| `sandHostPssKb` | {'int': 6151} |
| `sessionSyncPssKb` | {'int': 6151} |
| `supervisorPssKb` | {'int': 6151} |
| `uaGovernorPssKb` | {'int': 6151} |
| `unrecognizedNodeProcesses` | {'int': 6151} |
| `unrecognizedNodePssKb` | {'int': 6151} |
| `webBotAuthPssKb` | {'int': 6151} |
| `windowRouterPssKb` | {'int': 6151} |
| `xfcePanelPssKb` | {'int': 6151} |
| `xvfbPssKb` | {'int': 6151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1374} |
| `kind` | {'str': 1374} |
| `source` | {'str': 1374} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6151 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
