# sandbox_telemetry_parse — 2026-12-16 23:32:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4138198 lines=9007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4035 |
| `process_role_sample` | 4035 |
| `store_fuse_start` | 927 |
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
| `chromeBrowserPssKb` | {'int': 4035} |
| `chromeGpuPssKb` | {'int': 4035} |
| `chromeOtherPssKb` | {'int': 4035} |
| `chromeProcesses` | {'int': 4035} |
| `chromeProfiles` | {'int': 4035} |
| `chromeRendererMaxPssKb` | {'int': 4035} |
| `chromeRendererPssKb` | {'int': 4035} |
| `chromeRenderers` | {'int': 4035} |
| `chromeTabs` | {'int': 4035} |
| `chromeTabsProbedProfiles` | {'int': 4035} |
| `chromeUtilityPssKb` | {'int': 4035} |
| `desktopPssKb` | {'int': 4035} |
| `hostPssKb` | {'int': 4035} |
| `kind` | {'str': 4035} |
| `memAvailableKb` | {'int': 4035} |
| `memTotalKb` | {'int': 4035} |
| `otherPssKb` | {'int': 4035} |
| `processes` | {'int': 4035} |
| `pssFallbackProcesses` | {'int': 4035} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4035} |
| `boundedLogPssKb` | {'int': 4035} |
| `boxNodeOtherPssKb` | {'int': 4035} |
| `cookiePersistPssKb` | {'int': 4035} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4035} |
| `execDaemonWindowProcesses` | {'int': 4035} |
| `execDaemonWindowPssKb` | {'int': 4035} |
| `kind` | {'str': 4035} |
| `playwrightServerPssKb` | {'int': 4035} |
| `playwrightWorkerPssKb` | {'int': 4035} |
| `sandHostPssKb` | {'int': 4035} |
| `sessionSyncPssKb` | {'int': 4035} |
| `supervisorPssKb` | {'int': 4035} |
| `uaGovernorPssKb` | {'int': 4035} |
| `unrecognizedNodeProcesses` | {'int': 4035} |
| `unrecognizedNodePssKb` | {'int': 4035} |
| `webBotAuthPssKb` | {'int': 4035} |
| `windowRouterPssKb` | {'int': 4035} |
| `xfcePanelPssKb` | {'int': 4035} |
| `xvfbPssKb` | {'int': 4035} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 927} |
| `kind` | {'str': 927} |
| `source` | {'str': 927} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4035 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
